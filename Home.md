Welcome to the oauth-pkce wiki!


https://www.oauth.com/playground/authorization-code-with-pkce.html

```html
<p><a href="#" class="generate-code-verifier button">Generate Code Verifier</a></p>
```

```js
	$(".generate-code-verifier").click(function(e){
	  var code_verifier = generate_code_verifier();
	  $(".code-verifier").text(code_verifier);
	  Cookies.set("oauth2-code-verifier", code_verifier);
	  $(".generate-code-challenge").removeAttr("disabled");
	  e.preventDefault();
	});
```

assets\common.js

```js
function generate_code_verifier() {
  return random_string(48);
}
```

assets\crypto.js

```js
function random_string(len) {
  var arr = new Uint8Array(len);
  window.crypto.getRandomValues(arr);
  var str = base64_urlencode(dec2bin(arr));
  return str.substring(0, len);
}
```

Generate Code Challenge

```html
<p><a href="#" class="generate-code-verifier button">Generate Code Verifier</a></p>
<pre class="code-verifier"></pre>
<p><a href="#" class="generate-code-challenge button" disabled="disabled">Generate Code Challenge</a></p>
```

```js
$(".generate-code-challenge").click(function(e){
	$(".code-challenge").text(encodeURIComponent(generate_code_challenge($(".code-verifier").text())));
	$("*[data-step=1]").removeAttr("disabled");
	e.preventDefault();
});
```

[encodeURIComponent()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/encodeURIComponent)

assets\common.js

```js
function generate_code_challenge(verifier) {
  return base64_urlencode(sha256bin(verifier));
}
```

assets\crypto.js

```js
function sha256bin(ascii) {
  return hex2bin(sha256(ascii));
}

function base64_urlencode(str) {
  return btoa(str)
            .replace(/\+/g, '-')
            .replace(/\//g, '_')
            .replace(/=/g, '');
}
```

state

```
var state = generate_state();
Cookies.set("oauth2-state", state);
$(".oauth2-state").text(state);
```

assets\common.js

```js
function generate_state() {
  return random_string(16);
}
```
