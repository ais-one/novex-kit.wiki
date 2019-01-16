## Latest Release (14 Jan 2019 1800 +8 GMT)

[https://github.com/ais-one/vue-crud-x/releases/tag/0.1.5](https://github.com/ais-one/vue-crud-x/releases/tag/0.1.5)

## Upcoming Release (Planned - 28 Feb 2019)
 * Major work in progress to merge Nuxt & REST example. Nuxt will be SPA mode (2018 Dec 15)
 * Will try and add in websocket where update on one client will be pushed to other clients (2018 Dec 15)

### Version 0.1.6
 * fix: (issue 44) metadata from firestore
 * work in progress: REST API Example (merge Nuxt & REST example, use Nuxt SPA)
   * Important: deciding whether to use MongoDB or SQLite
     * We will use both...
   * Get relational example working
   * Login - Done
   * Show table - In progress
   * Show nested table (one to many) - In progress
   * Show table (many to many) - In progress

### DEPRECATED CODE TO BE REMOVED IN v0.2.0
 * v0.1.4 - CRUD operations to return object instead of number
 * v0.1.3 - use 'field' instead of 'type' for Form and Filter inputs

## TODO

### Priority
 * continue with REST implementation
 * automated testing

### Not Urgent
 * https://github.com/ais-one/vue-crud-x/issues/32
 * any more events needed? also, check on disabling
 * fix Date Range Issues... or check filters only on submit
 * GraphQL using Prisma or Hasura
 * https://github.com/vuetifyjs/vuetify/pull/5232
 * Take note of the following github issues
   * Fixed Table Header:
      * https://github.com/vuetifyjs/vuetify/issues/154
      * https://github.com/vuetifyjs/vuetify/pull/2868
      * https://github.com/vuetifyjs/vuetify/pull/3833
   * Infinite Scroll:  https://github.com/vuetifyjs/vuetify/issues/3538
 * No need vuelidate or vee-validate, use validation availble in Vuetify - see if it is possible to make common validation rules
 * Look into abort/timeout for async operations without abort/timeout feature
