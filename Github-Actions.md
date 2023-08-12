# Github Actions

By defining workflows through YAML files, it automates diverse tasks triggered by events such as code changes or pull requests. With the power to enforce coding standards, conduct tests, and facilitate smooth deployments, GitHub Actions significantly elevates collaboration, code integrity, and development velocity, making it an indispensable asset for modern software development.

## How to configure secrets

1. Create an ssh key to GitHub, on your computer type `ssh-keygen` and named as `github_actions`
2. Copy the content of the `public key` into the file `authorized_keys` on your EC2 instance
3. Copy the content of the `private key` into the GitHub secrets, so:
* Open the project, click on `settings`
* Create a new action secret named `SSH_KEY` and copy the value inside this secret (_make sure there are no spaces before and after the key value_)
4. Configure a secret to the IP of the instance, as `SSH_HOST`
5. Configure a secret to the sudo user of the instance, as `SSH_USER`
6. Configure a secret to the ssh port of the instance, as `SSH_PORT`

{% hint style="info" %}
**Info hints** are great for showing general information, or providing tips and tricks.
{% endhint %}
_Apple boy issue
adicionar a seguinte linha
PubkeyAcceptedKeyTypes=+ssh-rsa
ao arquivo sshd_config localizado em /etc/ssh/sshd_config do seu host remoto e tentar ver se resolve o problema.

Obs: depois de adicionar a instrução ao arquivo, reinicie o serviço do ssh no host.
sudo systemctl restart sshd_

![image](https://github.com/amandastecz/rentapi/assets/26572310/c242a0d9-f289-495a-b69a-f66b5da136ca)

## Example YAML file
1. Click on `setup a workflow yourself`

```yaml
name: CI

on:
  push:
    branches: [ main ]
    
    
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    
    steps:
      - uses: actions/checkout@v2
      
      - name: Setup Nodejs
        uses: actions/setup-node@v2
        with:
          node-version: 20
        
      - name: Install dependencies
        run: yarn
      
      - name: Build
        run: yarn build
      
      - name: Copy file via ssh key
        uses: appleboy/scp-action@v0.1.4
        with:
          host: ${{ secrets.SSH_HOST }}
          username: ${{ secrets.SSH_USER }}
          port: ${{ secrets.SSH_PORT }}
          key: ${{ secrets.SSH_KEY }}
          source: "., !node_modules"
          target: test
```

### References
* [Setup Nodejs](https://github.com/actions/setup-node)
* [Copy file via ssh key](https://github.com/marketplace/actions/scp-files)