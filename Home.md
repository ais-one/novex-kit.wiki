## Latest Release (2019 Apr 25 0815 +8 GMT)

[https://github.com/ais-one/vue-crud-x/releases/tag/0.1.11](https://github.com/ais-one/vue-crud-x/releases/tag/0.1.11)

## Upcoming Release (Planned - 25 May 2019)

### Version 0.1.12
 * improvement: add test from dredd.io when ready
 * improvement: more graphql features if possible (optimistic UI, refetch queries, cache)
 * chore: clean up and improve code when possible
 * chore: package updates
 * chore: monitor VuetifyJS 2 & VueJS 3 updates, start migration from beta release onwards

### DEPRECATED CODE TO BE REMOVED IN v0.2.0
 * v0.1.7 - remove import of vue components, use scoped-slots
 * v0.1.4 - CRUD operations to return object instead of number
 * v0.1.3 - use 'field' instead of 'type' for Form and Filter inputs

## TODO
 * More GraphQL features (Optimistic UI, refetchqueries, cache) if possible
 * Automated testing (dredd.io)
 * RESTful++ Backend For Testing
   * Non-essential items
     * Multiple File upload example (to local folder)
     * Single File upload example (to firebase storage)
     * Logging
     * Security Improvements
 * https://github.com/ais-one/vue-crud-x/issues/32
 * fix Date Range Issues... or check filters only on submit
 * https://github.com/vuetifyjs/vuetify/pull/5232
 * Take note of the following github issues
   * Fixed Table Header:
      * https://github.com/vuetifyjs/vuetify/issues/154
      * https://github.com/vuetifyjs/vuetify/pull/2868
      * https://github.com/vuetifyjs/vuetify/pull/3833
   * Infinite Scroll:  https://github.com/vuetifyjs/vuetify/issues/3538
 * No need vuelidate or vee-validate, use validation availble in Vuetify - see if it is possible to make common validation rules
