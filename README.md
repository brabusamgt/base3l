# base3l
Querying Base Gas Prices Programmatically (Python)  Base is known for stable fees, so I wrote a quick script to fetch and compare current gas conditions.
from web3 import Web3

w3 = Web3(Web3.HTTPProvider("https://mainnet.base.org"))

gas = w3.eth.gas_price
print(f"Current Base gas price: {gas}")
This can help optimize automation tools or batch transactions.
