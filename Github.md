## Github Registry
- [Delete a published package](https://docs.github.com/en/free-pro-team@latest/packages/publishing-and-managing-packages/deleting-a-package)
    - You can only delete a version of a private package

## Github APIs

- [Github Rest API](https://developer.github.com/v3/)
- [Github GraphQL API as latest](https://developer.github.com/v4/)
    - [No way to migrate](https://developer.github.com/v4/guides/migrating-from-rest/)

## Github Workflow
Badge
- Repository tab `Actions` -> Select a workflow (listed at left) -> [Create status badge] button (upper-right of workflow details) -> Event: default
### Github Cloud hosts runner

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
### [Self-host runner](https://docs.github.com/en/actions/hosting-your-own-runners/about-self-hosted-runners)
1. Settings -> Actions -> Add runner

### Self-lift OpenSource projects
- https://github.com/actions/checkout
- https://github.com/actions/virtual-environments
  - Github hosted runner