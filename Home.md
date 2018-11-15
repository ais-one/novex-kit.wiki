## Upcoming Release

### Version 0.1.3 - Estimate 2018 Nov 18 (was 2018 Nov 11) - Latest updates are in develop branch if you are keen to see progress
 * chore: upgraded to vuetify 1.3.7
 * improvement: add v-btn-toggle, grouped input [Alpha Version - Specification May Change]
 * improvement: [NON BREAKING CHANGE] please use 'field' instead of 'type' for Form & Filter inputs, 'type' will be deprecated and removed in future releases
 * bug fix: confirmation dialog logic for update and create was wrong
 * work in progress: REST API Example
   * Login - Done
   * Show table - In progress
   * Show nested table (one to many) - In progress
   * Show table (many to many) - In progress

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
