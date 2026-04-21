---
description: Framework-agnostic Web3 frontend patterns using Wagmi/Viem (Ethereum), Starknet.js (StarkNet), Privy authentication, and Zustand state. Use when building or reviewing Web3 UI code, adding wallet connection, reading/writing contracts, handling transaction states, or structuring state for onchain apps.
allowed-tools: Read, Glob, Grep, Edit, Write, WebSearch, WebFetch
---

# Web3 Frontend Development Guide

Framework-agnostic patterns for building Web3 frontends with Wagmi/Viem (Ethereum), Starknet.js (StarkNet), Privy authentication, and Zustand state management.

## Tech Stack

| Category | Technology | Version |
|----------|------------|---------|
| Ethereum | Wagmi | 2+ |
| Ethereum | Viem | 2+ |
| StarkNet | Starknet.js | 6+ |
| Auth | Privy | Latest |
| State | Zustand | 5+ |
| Async State | TanStack Query | 5+ |

## Project Setup

### Dependencies

```bash
# Ethereum (Wagmi + Viem)
npm install wagmi viem @tanstack/react-query

# StarkNet
npm install starknet get-starknet-core

# Authentication
npm install @privy-io/react-auth

# State Management
npm install zustand immer
```

### Provider Setup

```tsx
// providers/web3-provider.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { WagmiProvider, createConfig, http } from 'wagmi';
import { mainnet, sepolia, arbitrum, base } from 'wagmi/chains';
import { PrivyProvider } from '@privy-io/react-auth';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 30_000,
      refetchInterval: 60_000,
    },
  },
});

const wagmiConfig = createConfig({
  chains: [mainnet, sepolia, arbitrum, base],
  transports: {
    [mainnet.id]: http(),
    [sepolia.id]: http(),
    [arbitrum.id]: http(),
    [base.id]: http(),
  },
});

export function Web3Provider({ children }: { children: React.ReactNode }) {
  return (
    <PrivyProvider
      appId={process.env.NEXT_PUBLIC_PRIVY_APP_ID!}
      config={{
        loginMethods: ['email', 'wallet', 'google'],
        appearance: {
          theme: 'dark',
          accentColor: '#676FFF',
        },
        embeddedWallets: {
          createOnLogin: 'users-without-wallets',
        },
      }}
    >
      <QueryClientProvider client={queryClient}>
        <WagmiProvider config={wagmiConfig}>
          {children}
        </WagmiProvider>
      </QueryClientProvider>
    </PrivyProvider>
  );
}
```

---

## Wagmi + Viem (Ethereum)

### Reading Contract Data

```typescript
// hooks/use-token-balance.ts
import { useReadContract } from 'wagmi';
import { erc20Abi, type Address } from 'viem';

export function useTokenBalance(
  tokenAddress: Address | undefined,
  userAddress: Address | undefined
) {
  return useReadContract({
    address: tokenAddress,
    abi: erc20Abi,
    functionName: 'balanceOf',
    args: userAddress ? [userAddress] : undefined,
    query: {
      enabled: !!tokenAddress && !!userAddress,
      staleTime: 10_000,
      refetchInterval: 30_000,
    },
  });
}
```

### Writing to Contracts

```typescript
// hooks/use-token-transfer.ts
import { useWriteContract, useWaitForTransactionReceipt } from 'wagmi';
import { erc20Abi, type Address, parseUnits } from 'viem';

export function useTokenTransfer(tokenAddress: Address, decimals: number = 18) {
  const { writeContract, data: hash, isPending, error } = useWriteContract();

  const { isLoading: isConfirming, isSuccess } = useWaitForTransactionReceipt({
    hash,
  });

  const transfer = async (to: Address, amount: string) => {
    const parsedAmount = parseUnits(amount, decimals);

    writeContract({
      address: tokenAddress,
      abi: erc20Abi,
      functionName: 'transfer',
      args: [to, parsedAmount],
    });
  };

  return {
    transfer,
    hash,
    isPending,
    isConfirming,
    isSuccess,
    error,
  };
}
```

### Contract Class Pattern

```typescript
// lib/contracts/staking-contract.ts
import {
  type Address,
  type PublicClient,
  type WalletClient,
  getContract,
} from 'viem';
import { STAKING_ABI } from './abis/staking';

export class StakingContract {
  private readonly contract;
  private readonly walletClient?: WalletClient;

  constructor(
    address: Address,
    publicClient: PublicClient,
    walletClient?: WalletClient
  ) {
    this.contract = getContract({
      address,
      abi: STAKING_ABI,
      client: { public: publicClient, wallet: walletClient },
    });
    this.walletClient = walletClient;
  }

  // Read methods
  async getStakedAmount(user: Address): Promise<bigint> {
    return this.contract.read.stakedAmount([user]);
  }

  async getTotalStaked(): Promise<bigint> {
    return this.contract.read.totalStaked();
  }

  async getRewards(user: Address): Promise<bigint> {
    return this.contract.read.pendingRewards([user]);
  }

  // Write methods (require walletClient)
  async stake(amount: bigint): Promise<`0x${string}`> {
    if (!this.walletClient) {
      throw new Error('Wallet client required for write operations');
    }
    return this.contract.write.stake([amount]);
  }

  async unstake(amount: bigint): Promise<`0x${string}`> {
    if (!this.walletClient) {
      throw new Error('Wallet client required for write operations');
    }
    return this.contract.write.unstake([amount]);
  }

  async claimRewards(): Promise<`0x${string}`> {
    if (!this.walletClient) {
      throw new Error('Wallet client required for write operations');
    }
    return this.contract.write.claimRewards();
  }
}
```

### Contract Hook with Class

```typescript
// hooks/use-staking-contract.ts
import { useMemo } from 'react';
import { usePublicClient, useWalletClient } from 'wagmi';
import { StakingContract } from '@/lib/contracts/staking-contract';
import { STAKING_ADDRESS } from '@/config/contracts';

export function useStakingContract() {
  const publicClient = usePublicClient();
  const { data: walletClient } = useWalletClient();

  return useMemo(() => {
    if (!publicClient) return null;
    return new StakingContract(
      STAKING_ADDRESS,
      publicClient,
      walletClient ?? undefined
    );
  }, [publicClient, walletClient]);
}
```

### Multicall for Batched Reads

```typescript
// hooks/use-portfolio-data.ts
import { useReadContracts } from 'wagmi';
import { erc20Abi, type Address } from 'viem';

interface TokenConfig {
  address: Address;
  symbol: string;
  decimals: number;
}

export function usePortfolioBalances(
  tokens: TokenConfig[],
  userAddress: Address | undefined
) {
  const contracts = tokens.map((token) => ({
    address: token.address,
    abi: erc20Abi,
    functionName: 'balanceOf' as const,
    args: userAddress ? [userAddress] : undefined,
  }));

  const { data, isLoading, error, refetch } = useReadContracts({
    contracts,
    query: {
      enabled: !!userAddress && tokens.length > 0,
      staleTime: 15_000,
    },
  });

  const balances = data?.map((result, index) => ({
    ...tokens[index],
    balance: result.status === 'success' ? (result.result as bigint) : 0n,
    error: result.status === 'failure' ? result.error : null,
  }));

  return { balances, isLoading, error, refetch };
}
```

### Event Watching

```typescript
// hooks/use-transfer-events.ts
import { useWatchContractEvent } from 'wagmi';
import { erc20Abi, type Address, type Log } from 'viem';

interface TransferEvent {
  from: Address;
  to: Address;
  value: bigint;
  transactionHash: `0x${string}`;
}

export function useTransferEvents(
  tokenAddress: Address,
  onTransfer: (event: TransferEvent) => void
) {
  useWatchContractEvent({
    address: tokenAddress,
    abi: erc20Abi,
    eventName: 'Transfer',
    onLogs: (logs) => {
      logs.forEach((log) => {
        const { from, to, value } = log.args as {
          from: Address;
          to: Address;
          value: bigint;
        };
        onTransfer({
          from,
          to,
          value,
          transactionHash: log.transactionHash,
        });
      });
    },
  });
}
```

---

## Starknet.js (StarkNet)

### Provider Setup

```typescript
// lib/starknet/provider.ts
import { RpcProvider, constants } from 'starknet';

export const starknetProvider = new RpcProvider({
  nodeUrl: process.env.NEXT_PUBLIC_STARKNET_RPC_URL,
  chainId: constants.StarknetChainId.SN_MAIN,
});

export const starknetTestnetProvider = new RpcProvider({
  nodeUrl: process.env.NEXT_PUBLIC_STARKNET_TESTNET_RPC_URL,
  chainId: constants.StarknetChainId.SN_SEPOLIA,
});
```

### Wallet Connection

```typescript
// hooks/use-starknet-wallet.ts
import { useState, useCallback, useEffect } from 'react';
import { connect, disconnect } from 'get-starknet-core';
import { type AccountInterface, type ProviderInterface } from 'starknet';

interface StarknetWalletState {
  account: AccountInterface | null;
  address: string | null;
  isConnected: boolean;
  isConnecting: boolean;
  chainId: string | null;
}

export function useStarknetWallet() {
  const [state, setState] = useState<StarknetWalletState>({
    account: null,
    address: null,
    isConnected: false,
    isConnecting: false,
    chainId: null,
  });

  const connectWallet = useCallback(async () => {
    setState((prev) => ({ ...prev, isConnecting: true }));

    try {
      const starknet = await connect({
        modalMode: 'alwaysAsk',
        modalTheme: 'dark',
      });

      if (starknet?.isConnected && starknet.account) {
        setState({
          account: starknet.account,
          address: starknet.account.address,
          isConnected: true,
          isConnecting: false,
          chainId: starknet.chainId,
        });
      }
    } catch (error) {
      console.error('Failed to connect StarkNet wallet:', error);
      setState((prev) => ({ ...prev, isConnecting: false }));
    }
  }, []);

  const disconnectWallet = useCallback(async () => {
    await disconnect();
    setState({
      account: null,
      address: null,
      isConnected: false,
      isConnecting: false,
      chainId: null,
    });
  }, []);

  return {
    ...state,
    connect: connectWallet,
    disconnect: disconnectWallet,
  };
}
```

### Reading StarkNet Contracts

```typescript
// lib/starknet/contracts/erc20.ts
import { Contract, type AccountInterface, type ProviderInterface, uint256 } from 'starknet';
import { ERC20_ABI } from './abis/erc20';

export class StarknetERC20 {
  private readonly contract: Contract;

  constructor(
    address: string,
    providerOrAccount: ProviderInterface | AccountInterface
  ) {
    this.contract = new Contract(ERC20_ABI, address, providerOrAccount);
  }

  async balanceOf(account: string): Promise<bigint> {
    const result = await this.contract.balanceOf(account);
    return uint256.uint256ToBN(result.balance);
  }

  async totalSupply(): Promise<bigint> {
    const result = await this.contract.totalSupply();
    return uint256.uint256ToBN(result.totalSupply);
  }

  async decimals(): Promise<number> {
    const result = await this.contract.decimals();
    return Number(result.decimals);
  }

  async symbol(): Promise<string> {
    const result = await this.contract.symbol();
    return result.symbol;
  }
}
```

### Writing to StarkNet Contracts

```typescript
// lib/starknet/contracts/staking.ts
import {
  Contract,
  type AccountInterface,
  uint256,
  CallData,
} from 'starknet';
import { STAKING_ABI } from './abis/staking';

export class StarknetStaking {
  private readonly contract: Contract;
  private readonly account: AccountInterface;

  constructor(address: string, account: AccountInterface) {
    this.contract = new Contract(STAKING_ABI, address, account);
    this.account = account;
  }

  async stake(amount: bigint): Promise<string> {
    const u256Amount = uint256.bnToUint256(amount);

    const call = this.contract.populate('stake', [u256Amount]);
    const response = await this.account.execute(call);

    await this.account.waitForTransaction(response.transaction_hash);
    return response.transaction_hash;
  }

  async unstake(amount: bigint): Promise<string> {
    const u256Amount = uint256.bnToUint256(amount);

    const call = this.contract.populate('unstake', [u256Amount]);
    const response = await this.account.execute(call);

    await this.account.waitForTransaction(response.transaction_hash);
    return response.transaction_hash;
  }

  async multicall(calls: Array<{ method: string; args: unknown[] }>): Promise<string> {
    const populatedCalls = calls.map(({ method, args }) =>
      this.contract.populate(method, args)
    );

    const response = await this.account.execute(populatedCalls);
    await this.account.waitForTransaction(response.transaction_hash);
    return response.transaction_hash;
  }
}
```

### StarkNet Hook

```typescript
// hooks/use-starknet-token.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { StarknetERC20 } from '@/lib/starknet/contracts/erc20';
import { starknetProvider } from '@/lib/starknet/provider';
import { useStarknetWallet } from './use-starknet-wallet';

export function useStarknetTokenBalance(tokenAddress: string) {
  const { address, account } = useStarknetWallet();

  return useQuery({
    queryKey: ['starknet-balance', tokenAddress, address],
    queryFn: async () => {
      if (!address) return 0n;
      const token = new StarknetERC20(tokenAddress, starknetProvider);
      return token.balanceOf(address);
    },
    enabled: !!address && !!tokenAddress,
    staleTime: 15_000,
    refetchInterval: 30_000,
  });
}
```

---

## Privy Authentication

### Auth Hook

```typescript
// hooks/use-auth.ts
import { usePrivy, useWallets } from '@privy-io/react-auth';
import { useMemo } from 'react';

export function useAuth() {
  const {
    ready,
    authenticated,
    user,
    login,
    logout,
    linkWallet,
    unlinkWallet,
  } = usePrivy();

  const { wallets } = useWallets();

  const embeddedWallet = useMemo(
    () => wallets.find((w) => w.walletClientType === 'privy'),
    [wallets]
  );

  const externalWallet = useMemo(
    () => wallets.find((w) => w.walletClientType !== 'privy'),
    [wallets]
  );

  const activeWallet = externalWallet ?? embeddedWallet;

  return {
    isReady: ready,
    isAuthenticated: authenticated,
    user,
    wallets,
    embeddedWallet,
    externalWallet,
    activeWallet,
    login,
    logout,
    linkWallet,
    unlinkWallet,
  };
}
```

### Getting Viem Wallet Client from Privy

```typescript
// hooks/use-privy-wallet-client.ts
import { useWallets } from '@privy-io/react-auth';
import { useEffect, useState } from 'react';
import { type WalletClient, createWalletClient, custom } from 'viem';
import { mainnet } from 'viem/chains';

export function usePrivyWalletClient() {
  const { wallets } = useWallets();
  const [walletClient, setWalletClient] = useState<WalletClient | null>(null);

  const activeWallet = wallets[0];

  useEffect(() => {
    async function getWalletClient() {
      if (!activeWallet) {
        setWalletClient(null);
        return;
      }

      try {
        const provider = await activeWallet.getEthereumProvider();
        const client = createWalletClient({
          chain: mainnet,
          transport: custom(provider),
        });
        setWalletClient(client);
      } catch (error) {
        console.error('Failed to get wallet client:', error);
        setWalletClient(null);
      }
    }

    getWalletClient();
  }, [activeWallet]);

  return { walletClient, wallet: activeWallet };
}
```

### Auth Guard Component

```typescript
// components/auth-guard.tsx
import { useAuth } from '@/hooks/use-auth';

interface AuthGuardProps {
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function AuthGuard({ children, fallback }: AuthGuardProps) {
  const { isReady, isAuthenticated, login } = useAuth();

  if (!isReady) {
    return <div>Loading...</div>;
  }

  if (!isAuthenticated) {
    return (
      fallback ?? (
        <div>
          <p>Please connect to continue</p>
          <button onClick={login}>Connect</button>
        </div>
      )
    );
  }

  return <>{children}</>;
}
```

---

## Zustand State Management

### Web3 Store Pattern

```typescript
// stores/web3-store.ts
import { create } from 'zustand';
import { devtools, immer, persist } from 'zustand/middleware';
import { type Address } from 'viem';

interface Web3State {
  // Connection state
  chainId: number | null;
  address: Address | null;
  isConnected: boolean;

  // Transaction state
  pendingTxs: Map<string, PendingTransaction>;

  // UI state
  isWalletModalOpen: boolean;
  isNetworkModalOpen: boolean;

  // Actions
  setConnection: (chainId: number, address: Address) => void;
  clearConnection: () => void;
  addPendingTx: (hash: string, tx: PendingTransaction) => void;
  updateTxStatus: (hash: string, status: TxStatus) => void;
  removePendingTx: (hash: string) => void;
  setWalletModalOpen: (open: boolean) => void;
  setNetworkModalOpen: (open: boolean) => void;
}

interface PendingTransaction {
  hash: string;
  description: string;
  status: TxStatus;
  timestamp: number;
}

type TxStatus = 'pending' | 'confirmed' | 'failed';

const initialState = {
  chainId: null,
  address: null,
  isConnected: false,
  pendingTxs: new Map(),
  isWalletModalOpen: false,
  isNetworkModalOpen: false,
};

export const useWeb3Store = create<Web3State>()(
  devtools(
    persist(
      immer((set) => ({
        ...initialState,

        setConnection: (chainId, address) =>
          set((state) => {
            state.chainId = chainId;
            state.address = address;
            state.isConnected = true;
          }),

        clearConnection: () =>
          set((state) => {
            state.chainId = null;
            state.address = null;
            state.isConnected = false;
            state.pendingTxs.clear();
          }),

        addPendingTx: (hash, tx) =>
          set((state) => {
            state.pendingTxs.set(hash, tx);
          }),

        updateTxStatus: (hash, status) =>
          set((state) => {
            const tx = state.pendingTxs.get(hash);
            if (tx) {
              tx.status = status;
            }
          }),

        removePendingTx: (hash) =>
          set((state) => {
            state.pendingTxs.delete(hash);
          }),

        setWalletModalOpen: (open) =>
          set((state) => {
            state.isWalletModalOpen = open;
          }),

        setNetworkModalOpen: (open) =>
          set((state) => {
            state.isNetworkModalOpen = open;
          }),
      })),
      {
        name: 'web3-storage',
        partialize: (state) => ({
          // Only persist non-sensitive data
          chainId: state.chainId,
        }),
      }
    ),
    { name: 'web3-store' }
  )
);
```

### Domain Store Pattern

```typescript
// stores/staking-store.ts
import { create } from 'zustand';
import { devtools, immer } from 'zustand/middleware';

interface StakingState {
  // Data
  stakedAmount: bigint;
  pendingRewards: bigint;
  apr: number;

  // Loading states
  isLoading: boolean;
  isStaking: boolean;
  isUnstaking: boolean;
  isClaiming: boolean;

  // Error state
  error: string | null;

  // Actions
  setStakingData: (data: { staked: bigint; rewards: bigint; apr: number }) => void;
  setLoading: (loading: boolean) => void;
  setStaking: (staking: boolean) => void;
  setUnstaking: (unstaking: boolean) => void;
  setClaiming: (claiming: boolean) => void;
  setError: (error: string | null) => void;
  reset: () => void;
}

const initialState = {
  stakedAmount: 0n,
  pendingRewards: 0n,
  apr: 0,
  isLoading: false,
  isStaking: false,
  isUnstaking: false,
  isClaiming: false,
  error: null,
};

export const useStakingStore = create<StakingState>()(
  devtools(
    immer((set) => ({
      ...initialState,

      setStakingData: ({ staked, rewards, apr }) =>
        set((state) => {
          state.stakedAmount = staked;
          state.pendingRewards = rewards;
          state.apr = apr;
          state.isLoading = false;
        }),

      setLoading: (loading) =>
        set((state) => {
          state.isLoading = loading;
        }),

      setStaking: (staking) =>
        set((state) => {
          state.isStaking = staking;
        }),

      setUnstaking: (unstaking) =>
        set((state) => {
          state.isUnstaking = unstaking;
        }),

      setClaiming: (claiming) =>
        set((state) => {
          state.isClaiming = claiming;
        }),

      setError: (error) =>
        set((state) => {
          state.error = error;
        }),

      reset: () => set(initialState),
    })),
    { name: 'staking-store' }
  )
);

// Selectors
export const selectTotalValue = (state: StakingState) =>
  state.stakedAmount + state.pendingRewards;

export const selectIsActionPending = (state: StakingState) =>
  state.isStaking || state.isUnstaking || state.isClaiming;
```

### Combining Zustand with React Query

```typescript
// hooks/use-staking.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { useStakingStore, selectIsActionPending } from '@/stores/staking-store';
import { useStakingContract } from './use-staking-contract';
import { useAccount } from 'wagmi';

export function useStaking() {
  const queryClient = useQueryClient();
  const { address } = useAccount();
  const contract = useStakingContract();

  const store = useStakingStore();
  const isActionPending = useStakingStore(selectIsActionPending);

  // Fetch staking data
  const { data, isLoading, error } = useQuery({
    queryKey: ['staking', address],
    queryFn: async () => {
      if (!contract || !address) return null;
      const [staked, rewards] = await Promise.all([
        contract.getStakedAmount(address),
        contract.getRewards(address),
      ]);
      return { staked, rewards };
    },
    enabled: !!contract && !!address,
    staleTime: 15_000,
  });

  // Sync to Zustand store
  useEffect(() => {
    if (data) {
      store.setStakingData({
        staked: data.staked,
        rewards: data.rewards,
        apr: 0, // Calculate from contract or API
      });
    }
  }, [data]);

  // Stake mutation
  const stakeMutation = useMutation({
    mutationFn: async (amount: bigint) => {
      if (!contract) throw new Error('Contract not initialized');
      store.setStaking(true);
      return contract.stake(amount);
    },
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['staking', address] });
    },
    onSettled: () => {
      store.setStaking(false);
    },
  });

  return {
    ...store,
    isLoading,
    error,
    isActionPending,
    stake: stakeMutation.mutate,
    unstake: () => {}, // Similar pattern
    claim: () => {}, // Similar pattern
  };
}
```

---

## Error Handling

### Viem Error Handling

```typescript
// lib/errors/contract-errors.ts
import {
  BaseError,
  ContractFunctionRevertedError,
  UserRejectedRequestError,
  TransactionExecutionError,
} from 'viem';

export function handleContractError(error: unknown): string {
  if (error instanceof BaseError) {
    // User rejected
    if (error.walk((e) => e instanceof UserRejectedRequestError)) {
      return 'Transaction was rejected';
    }

    // Contract revert
    const revertError = error.walk(
      (e) => e instanceof ContractFunctionRevertedError
    );
    if (revertError instanceof ContractFunctionRevertedError) {
      const errorName = revertError.data?.errorName;
      return mapContractError(errorName);
    }

    // Transaction failed
    if (error.walk((e) => e instanceof TransactionExecutionError)) {
      return 'Transaction failed to execute';
    }

    return error.shortMessage || 'Transaction failed';
  }

  return 'An unexpected error occurred';
}

function mapContractError(errorName: string | undefined): string {
  switch (errorName) {
    case 'InsufficientBalance':
      return 'Insufficient balance';
    case 'InsufficientAllowance':
      return 'Please approve tokens first';
    case 'TransferFailed':
      return 'Token transfer failed';
    case 'Paused':
      return 'Contract is currently paused';
    case 'InvalidAmount':
      return 'Invalid amount specified';
    default:
      return `Contract error: ${errorName || 'Unknown'}`;
  }
}
```

### StarkNet Error Handling

```typescript
// lib/errors/starknet-errors.ts
import { LibraryError } from 'starknet';

export function handleStarknetError(error: unknown): string {
  if (error instanceof LibraryError) {
    // Parse StarkNet-specific errors
    if (error.message.includes('insufficient')) {
      return 'Insufficient balance or fee';
    }
    if (error.message.includes('rejected')) {
      return 'Transaction was rejected';
    }
    return error.message;
  }

  if (error instanceof Error) {
    return error.message;
  }

  return 'An unexpected error occurred';
}
```

---

## TypeScript Patterns

### Address Types

```typescript
// types/web3.ts
import { type Address as ViemAddress } from 'viem';

// Ethereum address (0x prefixed, 40 hex chars)
export type EthAddress = ViemAddress;

// StarkNet address (0x prefixed, 64 hex chars)
export type StarknetAddress = `0x${string}`;

// Transaction hash
export type TxHash = `0x${string}`;

// Generic chain address
export type ChainAddress = EthAddress | StarknetAddress;

// Type guard
export function isEthAddress(address: string): address is EthAddress {
  return /^0x[a-fA-F0-9]{40}$/.test(address);
}

export function isStarknetAddress(address: string): address is StarknetAddress {
  return /^0x[a-fA-F0-9]{64}$/.test(address);
}
```

### BigInt Serialization

```typescript
// lib/utils/bigint.ts

// For JSON serialization
export function serializeBigInt(value: bigint): string {
  return value.toString();
}

export function deserializeBigInt(value: string): bigint {
  return BigInt(value);
}

// JSON replacer/reviver for localStorage
export const bigIntReplacer = (_key: string, value: unknown) =>
  typeof value === 'bigint' ? { __type: 'bigint', value: value.toString() } : value;

export const bigIntReviver = (_key: string, value: unknown) =>
  value && typeof value === 'object' && '__type' in value && value.__type === 'bigint'
    ? BigInt((value as { value: string }).value)
    : value;
```

---

## Formatting Utilities

```typescript
// lib/utils/format.ts
import { formatUnits, parseUnits } from 'viem';

export function formatTokenAmount(
  amount: bigint,
  decimals: number,
  displayDecimals: number = 4
): string {
  const formatted = formatUnits(amount, decimals);
  const num = parseFloat(formatted);

  if (num === 0) return '0';
  if (num < 0.0001) return '<0.0001';

  return num.toLocaleString(undefined, {
    minimumFractionDigits: 0,
    maximumFractionDigits: displayDecimals,
  });
}

export function formatUSD(amount: number): string {
  return new Intl.NumberFormat('en-US', {
    style: 'currency',
    currency: 'USD',
    minimumFractionDigits: 2,
    maximumFractionDigits: 2,
  }).format(amount);
}

export function shortenAddress(address: string, chars: number = 4): string {
  return `${address.slice(0, chars + 2)}...${address.slice(-chars)}`;
}

export function formatTxHash(hash: string): string {
  return shortenAddress(hash, 6);
}
```

---

## Testing Patterns

### Mocking Wagmi

```typescript
// __tests__/hooks/use-token-balance.test.ts
import { renderHook, waitFor } from '@testing-library/react';
import { useTokenBalance } from '@/hooks/use-token-balance';
import { createTestWrapper } from '@/test/utils';

// Mock wagmi
vi.mock('wagmi', async () => {
  const actual = await vi.importActual('wagmi');
  return {
    ...actual,
    useReadContract: vi.fn(),
  };
});

describe('useTokenBalance', () => {
  it('returns balance when address is provided', async () => {
    const mockBalance = 1000000000000000000n; // 1 token

    vi.mocked(useReadContract).mockReturnValue({
      data: mockBalance,
      isLoading: false,
      error: null,
    } as any);

    const { result } = renderHook(
      () => useTokenBalance('0xToken...', '0xUser...'),
      { wrapper: createTestWrapper() }
    );

    await waitFor(() => {
      expect(result.current.data).toBe(mockBalance);
    });
  });
});
```

### Testing Zustand Stores

```typescript
// __tests__/stores/web3-store.test.ts
import { act, renderHook } from '@testing-library/react';
import { useWeb3Store } from '@/stores/web3-store';

describe('useWeb3Store', () => {
  beforeEach(() => {
    useWeb3Store.getState().clearConnection();
  });

  it('sets connection correctly', () => {
    const { result } = renderHook(() => useWeb3Store());

    act(() => {
      result.current.setConnection(1, '0x1234...');
    });

    expect(result.current.isConnected).toBe(true);
    expect(result.current.chainId).toBe(1);
    expect(result.current.address).toBe('0x1234...');
  });

  it('clears connection correctly', () => {
    const { result } = renderHook(() => useWeb3Store());

    act(() => {
      result.current.setConnection(1, '0x1234...');
      result.current.clearConnection();
    });

    expect(result.current.isConnected).toBe(false);
    expect(result.current.address).toBeNull();
  });
});
```

---

## Environment Variables

```bash
# .env.local

# Ethereum RPC
NEXT_PUBLIC_ETHEREUM_RPC_URL=https://eth-mainnet.g.alchemy.com/v2/...
NEXT_PUBLIC_SEPOLIA_RPC_URL=https://eth-sepolia.g.alchemy.com/v2/...
NEXT_PUBLIC_ARBITRUM_RPC_URL=https://arb-mainnet.g.alchemy.com/v2/...

# StarkNet RPC
NEXT_PUBLIC_STARKNET_RPC_URL=https://starknet-mainnet.g.alchemy.com/v2/...
NEXT_PUBLIC_STARKNET_TESTNET_RPC_URL=https://starknet-sepolia.g.alchemy.com/v2/...

# Privy
NEXT_PUBLIC_PRIVY_APP_ID=your-privy-app-id

# Contract Addresses
NEXT_PUBLIC_STAKING_ADDRESS=0x...
NEXT_PUBLIC_TOKEN_ADDRESS=0x...
```

---

## Common Pitfalls

1. **BigInt JSON serialization** - BigInt cannot be serialized to JSON directly. Use string conversion or custom serializers.

2. **Hydration mismatches** - Wallet state differs between server and client. Use `useEffect` or dynamic imports for wallet-dependent UI.

3. **Stale closures in callbacks** - Use refs or functional state updates in async callbacks to avoid stale data.

4. **Missing error boundaries** - Wrap contract interactions in try-catch and provide user feedback.

5. **Chain ID mismatches** - Always verify the connected chain matches your expected network before transactions.

6. **Approval before transfer** - ERC20 transfers from contracts require prior approval. Check allowance first.

7. **Gas estimation failures** - Simulate transactions before sending to catch revert errors early.

8. **StarkNet felt limitations** - StarkNet felt type has a max value. Use uint256 for large numbers.
