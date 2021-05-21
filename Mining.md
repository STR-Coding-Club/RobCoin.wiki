# Mining

RobCoin is a [proof-of-work cryptocurrency](https://en.bitcoin.it/wiki/Proof_of_work). RobCoin generates new blocks every N seconds. Users may attempt to find a valid proof-of-work for each block. The first miner to find a valid proof-of-work for a block will receive *1 RobCoin*.  

## Usage

1. Clone the repo
    ```sh
   git clone https://github.com/STR-Coding-Club/RobCoin
   ```
2. Install Required Libraries
   ```sh
   pip install
   ```
3. Generate Private Key
   ```sh
   python run_wallet.py
   ```

     #### Directory
        .
        ├── example
        ├── Logos
        ├── .gitignore
        ├── blockchain.py
        ├── ...
        ├── run_wallet.py
        ├── miner_address.txt
        ├── private_key.pem
        ├── README.md
        ├── LICENSE
        └── README.md
4. Run `run_miner.py`
   ```sh
   python run_miner.py
   ```
5. You're set! Keep `run_miner.py` open to accumulate RobCoin.