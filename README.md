# Yiimp MeowPow Stratum (nstyle)

This is a fully functional, modified stratum for Meowcoin (MeowPow algorithm) on Yiimp pools.

## Native Modifications:
- Correct injection of the `MEOWCOINMEOWPOW` padding in `progpow.cpp`.
- Optimized padding loop adjustments.
- Clean algorithm, respecting the original mainnet Epoch Length (7500).

## How to Compile on a New Machine:
1. Ensure Yiimp dependencies are installed.
2. In the root of this folder, run:
   `make clean`
   `make -j$(nproc)`
3. Copy the compiled binary to your pool directory:
   `cp stratum /home/crypto-data/yiimp/site/stratum/stratum-meowpow`
4. Use the `config.sample/meowpow.conf` file as a template for your configuration.
