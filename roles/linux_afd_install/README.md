# Role: Linux AFD Postcode Install | ansible-collection-infrastructure

| Category | Author(s) |
|----------|-----------|
| Linux & Storage | [charris-CH](https://github.com/charris-CH) |
&nbsp;
Installs the AFD Postcode Lookup application and updates its data, following the WI "AFD postcode update in AWS". The binaries are installed only if missing. New quarter data is staged in `data_YYYY_Qn`, the current `data` is moved to `data_old`, and the staged data is made live. The pcplus licence is then copied in and a test lookup confirms an address is returned.
&nbsp;
A `.afd_quarter` marker in the data directory records the loaded quarter, so re-runs skip the data download. CHIPS needs an application bounce to pick up new data; the licence is picked up automatically.
&nbsp;
Requires the AWS CLI on the target host, S3 read access for the host's IAM role, and internet access to the AFD website unless `linux_afd_install_test_postcode` is set.
&nbsp;
| Variable | Default | Description |
|:---------|:--------|:------------|
| `linux_afd_install_s3_bucket` | `shared-services.eu-west-2.resources.ch.gov.uk` | S3 bucket |
| `linux_afd_install_s3_prefix` | `pcplus` | Folder within the bucket |
| `linux_afd_install_file` | `afd_install.tar.gz` | Installer archive |
| `linux_afd_install_pcplus_license_file` | `pcplus.lic` | Licence file |
| `linux_afd_install_dir` | `/opt/pcplus` | Install directory |
| `linux_afd_install_data_dir` | `{{ linux_afd_install_dir }}/data` | Live data directory |
| `linux_afd_install_backup_dir` | `{{ linux_afd_install_dir }}/data_old` | Previous data backup |
| `linux_afd_install_tmp` | `/tmp` | Download location for the installer |
| `linux_afd_install_lookup_binary` | `{{ linux_afd_install_dir }}/bin_linux64/console/addresslookup` | Lookup binary |
| `linux_afd_install_aws_cli` | `/usr/local/bin/aws` | Full path to the AWS CLI |
| `linux_afd_install_owner` / `_group` | `root` | File ownership |
| `linux_afd_install_data_mode` | `0755` | Data file permissions |
| `linux_afd_install_quarter_marker` | `.afd_quarter` | Marker file recording the loaded quarter |
| `linux_afd_install_packages` | `[lynx]` | Required packages |
| `linux_afd_install_data_quarter` | `""` | Quarter as `YYYY_Qn`; empty uses the current quarter |
| `linux_afd_install_test_postcode` | `""` | Test postcode; empty fetches it from the AFD website |
| `linux_afd_install_afd_news_url` | `https://www.afd.co.uk/data-news/` | Page the test postcode is fetched from |