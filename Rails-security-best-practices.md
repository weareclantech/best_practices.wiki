Useful resources : [Rails best practices](https://github.com/ankane/secure_rails)
1. Use authentication gem (e.g., Device)
2. Use authorisation gem (e.g., Pundit)
3. Redirect to HTTPS :

`config.force_ssl = true`

4. Add domain to the [HSTS preload list](https://hstspreload.org) :
 
`config.ssl_options = {hsts: {subdomains: true, preload: true, expires: 1.year}}`

5. 