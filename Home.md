## Work In Progress & Planned Todo Items

- [Work-in-progress]
  - deployment
    - vm, pm2, SSH
    - docker container, kubernetes
    - firebase hosting / gcp cloud storage / AWS S3
  - backend
    - generic table crud frontend
  - frontend
    - generaic table crud backend
    - **Preparing for VueJS 3**
    - PWA cookbook (many things to consider)
    - web components or no bundler required UI framework, also make code more framework agnostic
- [TODO]
  - backend
    - long running process support such as tcp servers, cronjobs
    - add kafka working example
    - research websocket testing, improve coverage
    - research auto generated REST API and Testing (keep in view dredd.io)
    - JsonSchema
  - frontend
    - Handle/Test Signature input
    - Handle/Test Webcam input
    - e2e framework agnostic automated test for frontend (jsdom?)
    - Remove date-fns library and use native JS libraries for handling date, time
    - explore use of fetch API instead of axios (abort fetch, etc)
    - ant design version (kiv until web components / more UI framework agnostic code is implemened)
  - others
    - Make ES module build (only possible when UI framework e.g. Vuetify has ES module version)
    - ISO config definition naming (identify configs common to both FE and BE)
    - Should we change Vuex action setLayout to setPublic and setSecure?
    - graphql security & performance review

- [Findings]
  - Logging (Use APM instead?) - use console.log & morgan
  - use native html5 validation rather then Vuelidate / Vee-validate (major version changes is painful), worse-case use validation available in Vuetify
  - Related to validation Fix Date Range Input Validation Issues... (alternative is to check only on submit)

