<html><body>
<!--StartFragment--><p><strong>Vision:</strong></p>
<p>To export configurations from a Cloudflare zone and import into another zone as part of IaC or in the event where or issue with the cloudflare admin console or etc.</p>
<p>Pre-requites/set up for the export process using cf-terraforming:</p>
<ol>
<li>Ensure you have access to the Cloudflare accounts such as sandbox, UAT, production.</li>
<li>Install terraform.</li>
<li>Install the cf-terraforming command line utility from this link: <a href="https://github.com/cloudflare/cf-terraforming/releases">https://github.com/cloudflare/cf-terraforming/releases</a></li>
<li>Create an API token with permissions granted in the zone, account and user. As best practice, create an API token for each different environment so that it is easier for troubleshooting purposes.</li>
<li>Ensure that the zone marked for export is an active zone as it will affect the cf-terraforming command.</li>
<li>Check the API key and Zone ID in the export/generate command belongs to the zone which you want to export configuration from.</li>
</ol>
<p>Ensure that step 4 there is either Read or Edit permissions granted in the API token before moving on the step 5.</p>
<p>Below is a screenshot of all the permissions in the API token set up in order to run cf-terraforming.</p>
<p>Some of the resources that can be exported using cf-terraforming:</p>


Resource | Resource Scope
-- | --
cloudflare_access_application | Account
cloudflare_access_group | Account
cloudflare_access_identity_provider | Account
cloudflare_access_policy | Account
cloudflare_access_rule | Account
cloudflare_access_service_token | Account
cloudflare_account_member | Account
cloudflare_api_shield | Zone
cloudflare_argo | Zone
cloudflare_byo_ip_prefix | Account
cloudflare_certificate_pack | Zone
cloudflare_custom_hostname | Zone
cloudflare_custom_hostname_fallback_origin | Account
cloudflare_custom_pages | Account or Zone
cloudflare_custom_ssl | Zone
cloudflare_filter | Zone
cloudflare_firewall_rule | Zone
cloudflare_healthcheck | Zone
cloudflare_load_balancer | Zone
cloudflare_load_balancer_monitor | Account
cloudflare_load_balancer_pool | Account
cloudflare_logpush_job | Zone
cloudflare_origin_ca_certificate | Zone
cloudflare_page_rule | Zone
cloudflare_rate_limit | Zone
cloudflare_record | Zone
cloudflare_ruleset | Account or Zone
cloudflare_spectrum_application | Zone
cloudflare_tiered_cache | Zone
cloudflare_tunnel | Account
cloudflare_turnstile_widget | Account
cloudflare_url_normalization_settings | Zone
cloudflare_waf_override | Zone
cloudflare_waf_package | Zone
cloudflare_waiting_room | Zone
cloudflare_worker_route | Zone
cloudflare_workers_kv_namespace | Account
cloudflare_zone | Account
cloudflare_zone_lockdown | Zone
cloudflare_zone_settings_override | Zone


<p>Exported config files from <a href="http://kony-sib.dbs.com">kony-sib.dbs.com</a>:</p>
<p><a href="https://confluence.sgp.dbs.com:8443/dcifcnfl/download/attachments/549290755/export%20files%20from%20kony-sib.zip?version=1&amp;modificationDate=1694065798563&amp;api=v2">export files from kony-sib.zip</a></p>
<p>Pre-requites for the import process using cf-terraforming:</p>
<ol>
<li>Ensure that all the config files are saved in the same directory where terraform is installed in your local folder.</li>
<li>Create an API token with permissions granted in the zone, account and user.</li>
<li>Check the API key and Zone ID in the import command belongs to the zone which you want to import configuration into.</li>
</ol>
<p>The command below will help to create config in Cloudflare using the same resource file export from another zone.</p>
<p>Sample import cf-terraforming to input in CMD:</p>
<p>cf-terraforming import --resource-type &quot;cloudflare_record&quot; --email CLOUDFLARE_EMAIL --key $CLOUDFLARE_API_KEY --zone $CLOUDFLARE_ZONE_ID</p>
<p>An example from CMD if the import cf-terraforming is successful:</p>
<p>Check in the GUI of Cloudflare if the import configuration is reflected in the new zone.</p>
<p><strong>Useful links:</strong></p>
<p><a href="https://developers.cloudflare.com/fundamentals/api/troubleshooting/">Troubleshooting · Cloudflare Fundamentals docs</a></p>
<p><a href="https://developers.cloudflare.com/terraform/advanced-topics/import-cloudflare-resources/">Import Cloudflare resources · Cloudflare Terraform docs</a></p>
<p><a href="https://github.com/cloudflare/cf-terraforming#supported-resources">GitHub - cloudflare/cf-terraforming: A command line utility to facilitate terraforming your existing Cloudflare resources.</a></p>
<p><a href="https://developers.cloudflare.com/learning-paths/get-started/">https://developers.cloudflare.com/learning-paths/get-started/</a></p>
<!-- notionvc: ee8e7ba2-9aab-4ee2-a124-c33cdae865ca --><!--EndFragment-->
</body>
</html>**Vision:**

To export configurations from a Cloudflare zone and import into another zone as part of IaC or in the event where or issue with the cloudflare admin console or etc.

Pre-requites/set up for the export process using cf-terraforming:

1. Ensure you have access to the Cloudflare accounts such as sandbox, UAT, production.
2. Install terraform.
3. Install the cf-terraforming command line utility from this link: https://github.com/cloudflare/cf-terraforming/releases
4. Create an API token with permissions granted in the zone, account and user. As best practice, create an API token for each different environment so that it is easier for troubleshooting purposes.
5. Ensure that the zone marked for export is an active zone as it will affect the cf-terraforming command.
6. Check the API key and Zone ID in the export/generate command belongs to the zone which you want to export configuration from.

Ensure that step 4 there is either Read or Edit permissions granted in the API token before moving on the step 5.

Below is a screenshot of all the permissions in the API token set up in order to run cf-terraforming.


Some of the resources that can be exported using cf-terraforming:

| Resource | Resource Scope |
| --- | --- |
| cloudflare_access_application | Account |
| cloudflare_access_group | Account |
| cloudflare_access_identity_provider | Account |
| cloudflare_access_policy | Account |
| cloudflare_access_rule | Account |
| cloudflare_access_service_token | Account |
| cloudflare_account_member | Account |
| cloudflare_api_shield | Zone |
| cloudflare_argo | Zone |
| cloudflare_byo_ip_prefix | Account |
| cloudflare_certificate_pack | Zone |
| cloudflare_custom_hostname | Zone |
| cloudflare_custom_hostname_fallback_origin | Account |
| cloudflare_custom_pages | Account or Zone |
| cloudflare_custom_ssl | Zone |
| cloudflare_filter | Zone |
| cloudflare_firewall_rule | Zone |
| cloudflare_healthcheck | Zone |
| cloudflare_load_balancer | Zone |
| cloudflare_load_balancer_monitor | Account |
| cloudflare_load_balancer_pool | Account |
| cloudflare_logpush_job | Zone |
| cloudflare_origin_ca_certificate | Zone |
| cloudflare_page_rule | Zone |
| cloudflare_rate_limit | Zone |
| cloudflare_record | Zone |
| cloudflare_ruleset | Account or Zone |
| cloudflare_spectrum_application | Zone |
| cloudflare_tiered_cache | Zone |
| cloudflare_tunnel | Account |
| cloudflare_turnstile_widget | Account |
| cloudflare_url_normalization_settings | Zone |
| cloudflare_waf_override | Zone |
| cloudflare_waf_package | Zone |
| cloudflare_waiting_room | Zone |
| cloudflare_worker_route | Zone |
| cloudflare_workers_kv_namespace | Account |
| cloudflare_zone | Account |
| cloudflare_zone_lockdown | Zone |
| cloudflare_zone_settings_override | Zone |

The command below will help to create a .tf file which is the exported config file in the directory where terraform is installed.

sample export cf-terraforming to input in CMD:

cf-terraforming generate --email CLOUDFLARE_EMAIL --token CLOUDFLARE_API_TOKEN --zone cfzoneID -- resource-type "cloudflare_record" > [exporting-filename.tf](http://exporting-filename.tf/)

Sample .tf file output will look like this in notepad++


The following resources are not supported by terraform to generate or import configurations from CloudFlare:

| Resource | Resource Scope |
| --- | --- |
| cloudflare_access_policy | Account |
| cloudflare_api_token | User |
| cloudflare_authenticated_origin_pulls | Zone |
| cloudflare_authenticated_origin_pulls_certificate | Zone |
| cloudflare_logpull_retention | Zone |
| cloudflare_logpush_ownership_challenge | Zone |
| cloudflare_magic_firewall_ruleset | Account |
| cloudflare_waf_group | Zone |
| cloudflare_waf_rule | Zone |
| cloudflare_worker_cron_trigger | Account |
| cloudflare_worker_script | Account |
| cloudflare_workers_kv | Account |
| cloudflare_zone_dnssec | Zone |

Exported config files from [kony-sib.dbs.com](http://kony-sib.dbs.com/):

[[export files from kony-sib.zip](https://confluence.sgp.dbs.com:8443/dcifcnfl/download/attachments/549290755/export%20files%20from%20kony-sib.zip?version=1&modificationDate=1694065798563&api=v2)](https://confluence.sgp.dbs.com:8443/dcifcnfl/download/attachments/549290755/export%20files%20from%20kony-sib.zip?version=1&modificationDate=1694065798563&api=v2)

Pre-requites for the import process using cf-terraforming:

1. Ensure that all the config files are saved in the same directory where terraform is installed in your local folder.
2. Create an API token with permissions granted in the zone, account and user.
3. Check the API key and Zone ID in the import command belongs to the zone which you want to import configuration into.

The command below will help to create config in Cloudflare using the same resource file export from another zone.

Sample import cf-terraforming to input in CMD:

cf-terraforming import --resource-type "cloudflare_record" --email CLOUDFLARE_EMAIL --key $CLOUDFLARE_API_KEY --zone $CLOUDFLARE_ZONE_ID

An example from CMD if the import cf-terraforming is successful:


Check in the GUI of Cloudflare if the import configuration is reflected in the new zone.

**Useful links:**

[[Troubleshooting · Cloudflare Fundamentals docs](https://developers.cloudflare.com/fundamentals/api/troubleshooting/)](https://developers.cloudflare.com/fundamentals/api/troubleshooting/)

[[Import Cloudflare resources · Cloudflare Terraform docs](https://developers.cloudflare.com/terraform/advanced-topics/import-cloudflare-resources/)](https://developers.cloudflare.com/terraform/advanced-topics/import-cloudflare-resources/)

[[GitHub - cloudflare/cf-terraforming: A command line utility to facilitate terraforming your existing Cloudflare resources.](https://github.com/cloudflare/cf-terraforming#supported-resources)](https://github.com/cloudflare/cf-terraforming#supported-resources)

https://developers.cloudflare.com/learning-paths/get-started/