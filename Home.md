## Configure your `/etc/hosts` file.
If you have configured your `/etc/hosts` file in the past you can skip this step.

- Open a terminal and execute the following script https://github.com/RedHatInsights/insights-proxy/blob/master/scripts/patch-etc-hosts.sh

## Start the UI (You need to be connected to RedHat internal VPN)
- Clone this repository and checkout this PR
- Install NPM dependencies
```
npm ci
```
- Start the UI 
```
npm run start
```

Open your browser at https://stage.foo.redhat.com:1337/application-services/trusted-content

## How branches define the environment where this PR will be applied?
We currently have 4 branches:
- master => https://console.stage.redhat.com/preview/application-services/trusted-content (it does not work though)
- master-stable => https://console.stage.redhat.com/application-services/trusted-content
- prod-beta => https://console.redhat.com/beta/application-services/trusted-content
- prod-stable => https://console.redhat.com/application-services/trusted-content
