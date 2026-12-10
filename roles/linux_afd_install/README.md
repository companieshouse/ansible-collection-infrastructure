# Role: Linux AFD Postcode Install | ansible-collection-infrastructure

| Category | Author(s) |
|----------|-----------|
| Linux & Storage | [charris-CH](https://github.com/charris-CH) |
&nbsp;
Installs the AFD Postcode Lookup application, downloads the current quarter's data and licence from S3 into `/opt/pcplus/data`, and runs a test lookup.
Requires the `amazon.aws` collection, `boto3` on the target host, and S3 read access for the host's IAM role.
&nbsp;
| Variable | Default | Description |
|:---------|:--------|:------------|
| `linux_afd_install_s3_bucket` | `shared-services.eu-west-2.resources.ch.gov.uk` | S3 bucket |
| `linux_afd_install_s3_prefix` | `pcplus` | Folder within the bucket |
| `linux_afd_install_file` | `afd_install.tar.gz` | Installer archive |
| `linux_afd_install_pcplus_license_file` | `pcplus.lic` | Licence file |
| `linux_afd_install_dir` | `/opt/pcplus` | Install directory |
| `linux_afd_install_data_dir` | `{{ linux_afd_install_dir }}/data` | Data directory |
| `linux_afd_install_tmp` | `/tmp` | Download location |
| `linux_afd_install_lookup_binary` | `{{ linux_afd_install_dir }}/bin_linux64/console/addresslookup` | Lookup binary |
| `linux_afd_install_owner` / `_group` | `root` | File ownership |
| `linux_afd_install_packages` | `[lynx, python3-boto3]` | Required packages |
| `linux_afd_install_data_quarter` | `""` | Quarter as `YYYY_Qn`; empty uses the current quarter |
| `linux_afd_install_test_postcode` | `""` | Test postcode; empty fetches it from the AFD website (needs internet) |
| `linux_afd_install_afd_news_url` | `https://www.afd.co.uk/data-news/` | Page the test postcode is fetched from |