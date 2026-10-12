Protože je instance `i-08fe8a64d89f05ea9` (`eu-west-1`) zabezpečena podle AWS best practices pomocí **AWS Systems Manager (SSM) Session Manageru** (nemá do internetu otevřený SSH port `22`, takže na ni nemohou útočit botnety a nemusíte spravovat `.pem` klíče), můžete se k ní připojit třemi způsoby:

---

### 1. Nejrychlejší způsob: Přímo v prohlížeči přes AWS Console (bez instalace čehokoliv)

1. Otevřete **AWS Console** a přepněte se do zvoleného regionu **Ireland (`eu-west-1`)**:
   👉 `https://eu-west-1.console.aws.amazon.com/ec2/home?region=eu-west-1#Instances:instanceId=i-08fe8a64d89f05ea9`
2. Označte instanci **`polymarket-bot-data-instance`** (`i-08fe8a64d89f05ea9`) a klikněte vpravo nahoře na **Connect**.
3. Vyberte záložku **Session Manager** a klikněte na oranžové tlačítko **Connect**.
4. V novém okně prohlížeče se vám ihned otevře interaktivní bash terminál přímo na EC2 instanci.

---

### 2. Z lokálního terminálu (PowerShell / Windows Terminal) přes AWS CLI

Pokud se chcete připojovat přímo ze svého počítače z PowerShellu:

1. **Jednorázová instalace SSM pluginu pro AWS CLI** (pokud jej ještě nemáte):
   ```powershell
   winget install Amazon.SessionManagerPlugin
   ```
   *(Po instalaci restartujte okno PowerShellu.)*

2. **Připojení k interaktivnímu terminálu instance**:
   ```powershell
   aws ssm start-session --region eu-west-1 --target i-08fe8a64d89f05ea9
   ```

---

### 3. Zpřístupnění REST API (`:8084`) na váš `localhost` (Port Forwarding přes SSM)

Pokud si chcete ze svého PC v prohlížeči nebo přes `curl` zobrazit `http://localhost:8084/api/collector/status` (bez otevírání portu do internetu):

```powershell
aws ssm start-session `
  --region eu-west-1 `
  --target i-08fe8a64d89f05ea9 `
  --document-name AWS-StartPortForwardingSession `
  --parameters '{\"portNumber\":[\"8084\"],\"localPortNumber\":[\"8084\"]}'
```
Dokud necháte tento příkaz běžet, máte v prohlížeči na svém PC dostupný stav kolektoru na adrese:
👉 `http://localhost:8084/api/collector/status`

---

### Užitečné příkazy po připojení na instanci

Po připojení přes Session Manager (bod 1 nebo 2) se přepněte na `ec2-user` nebo `root` (`sudo su -`) a můžete používat:

- **Živý výpis logů aplikace Data Collector:**
  ```bash
  sudo docker logs -f --tail 100 polymarket-bot-data
  ```
- **Kontrola stavu všech streamů a počtu zapsaných záznamů:**
  ```bash
  curl -s http://localhost:8084/api/collector/status | jq .
  ```
- **Kontrola nasbíraných `.jsonl.zst` souborů na 50 GB EBS disku:**
  ```bash
  ls -lhR /mnt/ebs/polymarket-data/collector
  ```
- **Kontrola volného místa na EBS disku:**
  ```bash
  df -h /mnt/ebs/polymarket-data
  ```