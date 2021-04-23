### intro
A brokers network distributes messages including tasks and status.

### release
branch: service-broker

### setup
- download binary for your os
- download default config.toml to binary path
- execute binary with option "-h" for cli manual, eg: ```./service-broker -h```
- execute binary with option "-k" for key generation, eg: ```./service-broker -k```
- copy paste secret from last step into config.toml
- execute binary