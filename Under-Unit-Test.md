## How to mock dorapan

Before require('dorapan'):

```javascript
require('dorapan/test').mock({
  appName: 'shimAppName',
  appDir: '/shim/app/dir'
});
```