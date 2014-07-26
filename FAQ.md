#### 1. How do I deal with Cross Site Request Forgery protection?
See this issue: [#40](https://github.com/nervgh/angular-file-upload/issues/40)

For example, in Ruby on Rails, add an additional header, and use [this method](http://stackoverflow.com/questions/14734243/rails-csrf-protection-angular-js-protect-from-forgery-makes-me-to-log-out-on#answers) for verifying XSRF:

```javascript
var csrf_token = document.querySelector('meta[name="csrf-token"]').getAttribute('content');

var uploader = $scope.uploader = new FileUploader({
    // your code here...
    headers : {
        'X-CSRF-TOKEN': csrf_token // X-CSRF-TOKEN is used for Ruby on Rails Tokens
    },
    //...
});
```

#### 2. How to update FileItem options before uploading?
You can use [uploader callback](https://github.com/nervgh/angular-file-upload/wiki/Module-API#callbacks) or [item callback](https://github.com/nervgh/angular-file-upload/wiki/Module-API#callbacks-1):
```js
uploader.onBeforeUploadItem(function(item) {/* your code here */});
// or
item.onBeforeUpload(function() {/* your code here */});
```

#### 3. I need custom options. Are there they?
Yes. See [directives API](https://github.com/nervgh/angular-file-upload/wiki/Module-API#directives).

#### 4. "No file chosen" or "Re-add same file"
By default the `value` property of input element cleared after selection of files if the input have `multiple` attribute. If you do not clean this property then "change" event will not be fired if you select same file.
You can manage this behavior:
* Using `multiple` attribute
```html
<!-- will be cleared -->
<input type="file" nv-file-select uploader="{FileUploader}" multiple/>
<!-- won't be cleared -->
<input type="file" nv-file-select uploader="{FileUploader}"/>
```
* Override js function
```js
FileUploader.FileSelect.prototype.isEmptyAfterSelection = function() {
    return {Boolean}; // true|false
};
```
See [this function](https://github.com/nervgh/angular-file-upload/blob/v1.0.2/src/module.js#L1036) and [change handler](https://github.com/nervgh/angular-file-upload/blob/v1.0.2/src/module.js#L1053).