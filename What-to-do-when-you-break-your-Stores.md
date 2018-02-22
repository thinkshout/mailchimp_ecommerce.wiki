Did you break all your stores during development?

    <?php
    
    try {
      /* @var \Mailchimp\MailchimpEcommerce $mc_ecommerce */
      $mc_ecommerce = mailchimp_get_api_object('MailchimpEcommerce');
      $stores_result = $mc_ecommerce->getStores();
      foreach ($stores_result->stores as $store) {
        $mc_ecommerce->DeleteStore($store->id);
      }
    }
    catch (Exception $e) {
      mailchimp_ecommerce_log_error_message('Unable to get store: ' . $e->getMessage());
      mailchimp_ecommerce_show_error($e->getMessage());
    }

Reinstall command:

    drush pm-uninstall mailchimp_ecommerce_ubercart -y;drush pm-uninstall mailchimp_ecommerce -y; drush en -y mailchimp_ecommerce_ubercart


D7 Reinstall command:

    drush dis mailchimp_ecommerce_ubercart -y; drush dis mailchimp_ecommerce_ubercart -y; drush pm-uninstall mailchimp_ecommerce_ubercart -y;drush pm-uninstall mailchimp_ecommerce -y; drush en -y mailchimp_ecommerce_ubercart