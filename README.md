# BitCoin_Data_Pipeline
This repository is to build a BitCoin data pipeline with dbt Core + Snowflake +Python

For Python-
Install and verify version. 
>python --version
Python 3.13.13
Create dir and install dbt
>python -m venv venv
>activate
>pip installl dbt-core==1.11.11 dbt-snowflake==1.9.4
>
>dbt--version
>git-version
>VS code setup
DBT int and first commit
>dbt init
>Profile BTC written to C:\Users\Kashaf\.dbt\profiles.yml using target's profile_template.yml
>Check- dbt debug
>
>D:\BTC\BTC> git init
>git status
>git add .


Key-Pair authentication
1. Generate the private keys - openssl genrsa 2048 | openssl pkcs8 -topk8 -inform PEM -out rsa_key.p8 -nocrypt
2. Generate a public key
3. 3. Assign the public key to a Snowflake user - ALTER USER namara SET RSA_PUBLIC_KEY='MIIBI....';
**1. Source: AWS Public Blockchain Data**
Blockchain dataset - Maintained by - Path:
- Bitcoin - AWS - s3://aws-public-blockchain/v1.0/btc/

Silver layer: Read data from AWS using Snowflake external stage
