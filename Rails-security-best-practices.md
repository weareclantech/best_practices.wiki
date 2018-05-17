Useful resources : [Rails best practices](https://github.com/ankane/secure_rails)
1. Use authentication gem (e.g., Device)
2. Use authorisation gem (e.g., Pundit)
3. Redirect to HTTPS
4. Add domain to the HSTS Preload List :
 
`config.ssl_options = {hsts: {subdomains: true, preload: true, expires: 1.year}}`