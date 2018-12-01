## Upcoming Release (Planned - 01 Dec 2018 2100 +8 GMT)

### Version 0.1.4
 * NO BREAKING CHANGES
 * chore: upgraded to vuetify 1.3.11
 * improvement: hide vue-i18n warning messages - @/lang.js
 * improvement: you can return your own object for CRUD operations (see readme). return of hard-coded numbers will be DEPRECATED
 * improvement: you can customize toolbar buttons and optionally have text below toolbar button (space limited though) - see @/pages/Crud/party.js & @/pages/Crud/party-inline.js
 * improvement: create, update & delete events also emit the crudOps result (property named 'res'). if the operation did not return anything, res is undefined
 * improvement: [SOMEWHAT - NEEDS MORE TESTING] - fixed header [https://github.com/vuetifyjs/vuetify/issues/1547](https://github.com/vuetifyjs/vuetify/issues/1547)
 * improvement: allow user to hide filter button on toolbar (crudTable.showFilterButton = false)
 * work in progress: REST API Example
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
