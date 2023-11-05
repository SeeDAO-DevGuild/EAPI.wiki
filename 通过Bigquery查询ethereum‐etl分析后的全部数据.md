# 通过Bigquery查询ethereum-etl分析后的全部数据，以Python为例

## 注册google云服务
```
cloud.google.com
```

## 安装第三方包
```
pip install google-cloud-bigquery
```

## 创建凭据
```
https://console.cloud.google.com/iam-admin/
```


## 调用代码
```

from google.cloud import bigquery

# Construct a BigQuery client object.

# 服务账号Json路径
service_account_key = ""

client = bigquery.Client.from_service_account_json(service_account_key)

query = """
    SELECT contracts.address, COUNT(1) AS tx_count
    FROM `bigquery-public-data.crypto_ethereum.contracts` AS contracts
    JOIN `bigquery-public-data.crypto_ethereum.transactions` AS transactions ON (transactions.to_address = contracts.address)
    WHERE contracts.is_erc721 = TRUE
    GROUP BY contracts.address
    ORDER BY tx_count DESC
    LIMIT 10
"""
query_job = client.query(query)

print("The query data:")
for row in query_job:
    print(row)

```
```
The query data:
Row(('0x06012c8cf97bead5deae237070f9587f8e7a266d', 4960338), {'address': 0, 'tx_count': 1})
Row(('0x06a6a7af298129e3a2ab396c9c06f91d3c54aba8', 646454), {'address': 0, 'tx_count': 1})
Row(('0xd73be539d6b2076bab83ca6ba62dfe189abc6bbe', 443207), {'address': 0, 'tx_count': 1})
Row(('0x1a94fce7ef36bc90959e206ba569a12afbc91ca1', 181168), {'address': 0, 'tx_count': 1})
Row(('0xf5b0a3efb8e8e4c201e2a935f110eaaf3ffecb8d', 148228), {'address': 0, 'tx_count': 1})
Row(('0x7fdcd2a1e52f10c28cb7732f46393e297ecadda1', 119841), {'address': 0, 'tx_count': 1})
Row(('0x8c9b261faef3b3c2e64ab5e58e04615f8c788099', 109473), {'address': 0, 'tx_count': 1})
Row(('0x2a46f2ffd99e19a89476e2f62270e0a35bbf0756', 107350), {'address': 0, 'tx_count': 1})
Row(('0xb932a70a57673d89f4acffbe830e8ed7f75fb9e0', 82913), {'address': 0, 'tx_count': 1})
Row(('0xf915bbfbb6c097dc327e64eec55e9ef4d110d627', 78974), {'address': 0, 'tx_count': 1})
```
