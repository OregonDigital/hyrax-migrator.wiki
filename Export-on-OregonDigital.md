Once any of the following actions have been taken, running any of the actions will update the existing bags.
```
# Export metadata and content
RAILS_ENV=production bundle exec rake migration:export_all export_dir=/od2_migration/exports name=baseball pidlist=baseball_pids.txt

# Export metadata only
RAILS_ENV=production bundle exec rake migration:export_metadata_only export_dir=/od2_migration/exports name=baseball pidlist=baseball_pids.txt

# Export content files
RAILS_ENV=production bundle exec rake migration:export_content_only export_dir=/od2_migration/exports name=baseball pidlist=baseball_pids.txt
```