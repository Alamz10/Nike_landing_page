# Nike_landing_page

You can import the below repo to clone the Nike landing page sample website code to your Azure Repos:

https://github.com/piyushsachdeva/nike_landing_page.git

Note: You must set the app settings as below to disable all file caching:

WEBSITE_DYNAMIC_CACHE=0
WEBSITE_LOCAL_CACHE_OPTION=Never
Architectural diagram

Build Pipeline YAML code:


```
trigger: 
- main

stages:
- stage: Build
  jobs:
  - job: Build
    pool:
      vmImage: 'ubuntu-latest'
    steps:
    - task: Npm@1
      inputs:
        command: 'custom'
        customCommand: 'install -D tailwindcss postcss autoprefixer'
    - task: Npm@1
      inputs:
        command: 'custom'
        customCommand: 'run build'

    - task: Npm@1
      inputs:
        command: 'publish'
        workingDir: './dist'
        publishRegistry: 'useFeed'
        publishFeed: '$FEED_DETAILS'
```

Post-deployment inline script in the Release pipeline:
```
cp -rf /home/site/wwwroot/package/* /home/site/wwwroot/
```
