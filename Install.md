### Install kubectl on linux (wsl2)
Source link: https://kubernetes.io/docs/tasks/tools/install-kubectl-linux/
1. Download the latest release with the command:   
`curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"`

Note:   
To download a specific version, replace the `$(curl -L -s https://dl.k8s.io/release/stable.txt)` portion of the command with the specific version.

For example, to download version 1.27.3 on Linux x86-64, type:   

`curl -LO https://dl.k8s.io/release/v1.27.3/bin/linux/amd64/kubectl`   
And for Linux ARM64, type:   

`curl -LO https://dl.k8s.io/release/v1.27.0/bin/linux/arm64/kubectl`   

2. Validate the binary (optional)   
Download the kubectl checksum file:   
`curl -LO "https://dl.k8s.io/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"`   

Validate the kubectl binary against the checksum file:   
`echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check`   

If valid, the output is:   
`kubectl: OK`   

If the check fails, sha256 exits with nonzero status and prints output similar to:   

```
kubectl: FAILED
sha256sum: WARNING: 1 computed checksum did NOT match
```

3. Install kubectl   
`sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl`   

4. Test to ensure the version you installed is up-to-date:   

`kubectl version --client`   

### Optional kubectl configurations and plugins

`source /usr/share/bash-completion/bash_completion`   

Enable kubectl autocompletion   

`echo 'source <(kubectl completion bash)' >>~/.bashrc`   

If you have an alias for kubectl, you can extend shell completion to work with that alias:   
```
echo 'alias k=kubectl' >>~/.bashrc
echo 'complete -o default -F __start_kubectl k' >>~/.bashrc
```   
After reloading your shell, kubectl autocompletion should be working. To enable bash autocompletion in current session of shell, source the ~/.bashrc file:   

`source ~/.bashrc`   