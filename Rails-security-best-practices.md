Useful resources : 
* [resource mainly used for this list](https://github.com/ankane/secure_rails) 
* [other great checklist](https://github.com/brunofacca/zen-rails-security-checklist)


1. Use authentication gem (e.g., Device for rails Apps, Signature or Tiddle for Rails APIs)
2. Use authorisation gem (e.g., Pundit)
3. Use [SecureHeaders](https://github.com/twitter/secure_headers) : [explanation of how it works on rails](https://www.slideshare.net/matiaskorhonen/rails-and-content-security-policies-66794456?trk=v-feed)

4. Redirect to HTTPS and Add domain to the [HSTS preload list](https://hstspreload.org) (see explanation : [hsts in rails](https://blog.bigbinary.com/2016/08/24/rails-5-adds-more-control-to-fine-tuning-ssl-usage.html) ): 

`config.force_ssl = true`
`config.ssl_options = {hsts: {subdomains: true, preload: true, expires: 1.year}}`

5. Prevent [host header injection](http://carlos.bueno.org/2008/06/host-header-injection.html) - add the following to config/environments/production.rb

`config.action_controller.default_url_options = {host: "www.weareclan.co"}
config.action_controller.asset_host = "www.weareclan.co"`

6. Make sure sensitive request parameters aren’t logged - for example add the following to config/initializers/filter_parameter_logging.rb

`Rails.application.config.filter_parameters += [:credit_card_number]`

7. Enforce request throttling on key routes such as /login, using the gem [Rack Attack](https://github.com/kickstarter/rack-attack) middleware

8. Notify users of password changes

9. Notify users of email address changes - send an email to both the old and new address

10. Don't store credentials in the GitHub repository, use the gem [Figaro](https://github.com/laserlemon/figaro)

11. Use [Brakeman](https://github.com/presidentbeef/brakeman) to run static security analysis of the code