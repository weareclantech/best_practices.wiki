Useful resources : [Rails best practices](https://github.com/ankane/secure_rails)

1. Use authentication gem (e.g., Device)
2. Use authorisation gem (e.g., Pundit)
3. Redirect to HTTPS :

`config.force_ssl = true`

4. Add domain to the [HSTS preload list](https://hstspreload.org) (see explanation : [hsts in rails](https://blog.bigbinary.com/2016/08/24/rails-5-adds-more-control-to-fine-tuning-ssl-usage.html) ):
 
`config.ssl_options = {hsts: {subdomains: true, preload: true, expires: 1.year}}`

5. Prevent [host header injection](http://carlos.bueno.org/2008/06/host-header-injection.html) - add the following to config/environments/production.rb

`config.action_controller.default_url_options = {host: "www.yoursite.com"}
config.action_controller.asset_host = "www.yoursite.com"`

6. Make sure sensitive request parameters aren’t logged - add the following to config/initializers/filter_parameter_logging.rb

`Rails.application.config.filter_parameters += [:credit_card_number]`