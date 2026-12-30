# Week 9 — XSS exercise and fix
1. **Unsafe experiment (do not deploy):** rendering user input with `element.innerHTML = userInput` can interpret markup and script-capable HTML.
2. **Safe fix:** use `element.textContent = userInput`, React's normal text interpolation (`{value}`), and validate inputs on the server.
3. Do not disable browser security controls. Avoid inserting untrusted strings into HTML, URLs, CSS, or script contexts.
4. Passwords are hashed with bcrypt; the API returns a JWT on login. Protected routes must verify the bearer token and enforce authorization.
