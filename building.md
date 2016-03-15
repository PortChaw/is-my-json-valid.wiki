wrapped the code from https://wzrd.in/standalone/is-my-json-valid@latest as a AngularJS module/service (which was cribbed from https://github.com/PortChaw/angular-chrome-app-websocket-server/blob/master/http.js):

__header__:
```
(function(){

"use strict";

/**
 * @ngdoc service
 * @name jsonValidationService
 */

angular.module("is-my-json-valid", [])
.service("jsonValidationService",
["$log",
function($log)
{
  var serviceObj = {};
```
__middle__:
Copied in source from  https://wzrd.in/standalone/is-my-json-valid@latest verbatim and replaced all instances of `window` with `serviceObj`. This will then use the local service singleton object rather than the global `window` object, which we then return, so that caller can say `jsonValidationService.isMyJsonValid(foo, bar)`.

__footer__:
```
  return serviceObj;
}
]);
})();
```