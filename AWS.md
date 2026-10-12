### Připojení k EC2 instanci přes AWS CLI SSM
Instalace SSM pluginu do AWS CLI
```
winget install Amazon.SessionManagerPlugin
```
Připojení
```
aws ssm start-session --region eu-west-1 --target i-08fe8a64d89f05ea9
```