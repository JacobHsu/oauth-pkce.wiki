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

