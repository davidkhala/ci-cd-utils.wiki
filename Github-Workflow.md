# Badge
- Repository tab `Actions` -> Select a workflow (listed at left) -> [Create status badge] button (upper-right of workflow details) -> Event: default

# Actions
`action.yaml`
- [branding cheatsheet](https://github.com/haya14busa/github-action-brandings)

# Runner
## Github Cloud hosts runner
- [Self-lift source](https://github.com/actions/virtual-environments)
- [hardware](https://docs.github.com/en/actions/using-github-hosted-runners/about-github-hosted-runners#supported-runners-and-hardware-resources)
  - Hardware specification for Windows and Linux virtual machines: [`Standard_DS2_v2` in Microsoft Azure](https://docs.microsoft.com/en-us/azure/virtual-machines/dv2-dsv2-series#dsv2-series)
    - 2-core CPU
    - 7 GB of RAM memory
    - 14 GB of SSD disk space
  - GitHub hosts macOS runners in GitHub's own macOS Cloud. Hardware specification for macOS virtual machines
    - 3-core CPU
    - 14 GB of RAM memory
    - 14 GB of SSD disk space
  - The GitHub-hosted runner application is a fork of the Azure Pipelines Agent. Inbound ICMP packets are blocked for all Azure virtual machines, so ping or traceroute commands might not work. 
  - To get a list of IP address ranges that GitHub Actions uses for GitHub-hosted runners, you can use the GitHub REST API. The list of GitHub Actions IP addresses returned by the API is updated once a week.
- [GitHub runners are placed in Azure. Ping doesn't work in azure by design.](https://github.com/actions/runner-images/issues/1519#issuecomment-683790054)
- Windows Runner does not support nested virtualization, which is required to run Linux containers directly
## [Self-host runner](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)
1. Settings -> Actions -> Add runner



