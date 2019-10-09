## Setup

### Hyrax migrator configurations

config/initializers/hyrax.rb
```
config.batch_user_key = 'gregorio.luisramirez@oregonstate.edu'
config.audit_user_key = 'gregorio.luisramirez@oregonstate.edu'
```
config/initializers/hyrax_migrator.rb
```
config.skip_field_mode = true
config.migration_user = 'gregorio.luisramirez@oregonstate.edu'
```
### Tasks on a fresh OD2 Install

Default admin set and collection
```
bundle exec rails hyrax:default_admin_set:create
bundle exec rails hyrax:default_collection_types:create
```

Default OD2 admin sets and collections
```
bundle exec rake oregon_digital:create_admin_sets
bundle exec rake oregon_digital:create_collections
```

Load workflows
```
bundle exec rails hyrax:workflow:load
```

## Ingest a bag
Pending


## Ingest a collection or group of bags in a folder
Pending

## Other Tasks

### Bulk delete by collection

Add to OD2 `lib/tasks/migration/bulk_delete.rake` and set `batch_name` to a the folder name inside the path defined at `config.ingest_local_path` (defaults to `/data/tmp` in `config/initializers/hyrax_migrator.rb`) in OD2. 

Example 

When `batch_name` is `batch_baseball`, the task bellow will scan bags at `/data/tmp/batch_baseball` to get the PIDs to be removed for this folder/collection.

lib/tasks/migration/bulk_delete.rake
```
# frozen_string_literal: true

namespace :migration do
  desc 'Bulk delete migrated items'
  task bulk_delete: :environment do
    batch_name = 'batch_baseball'
    begin
      file_name = "bulk-delete-migrated-#{Date.today}.log"
      logger = Logger.new(File.join(Rails.root, 'log', file_name))
      puts "Delete works already migrated at #{batch_name}"
      c = Hyrax::Migrator::Configuration.new
      batch_path = File.join(c.ingest_local_path, batch_name)
      bag_zip_files = Dir.entries(batch_path).select { |e| File.file?(File.join(batch_path, e)) && File.extname(e) == '.zip' }
      bag_zip_files.each do |zip_file|
        pid = File.basename(zip_file, File.extname(zip_file))
        puts "Deleting work #{pid}"
        gid = ActiveFedora::Base.find(pid).to_global_id.to_s if ActiveFedora::Base.exists?(pid)
        Sipity::Entity.find_by(proxy_for_global_id: gid).delete if Sipity::Entity.find_by(proxy_for_global_id: gid).present?
        ActiveFedora::Base.find(pid).delete if ActiveFedora::Base.exists?(pid)
        ActiveFedora::Base.eradicate(pid)
        Hyrax::Migrator::Work.find_by_pid(pid).delete if Hyrax::Migrator::Work.find_by_pid(pid).present?
        logger.info("Successfully deleted #{pid}")
      end
      puts "Done"
    rescue StandardError => e
      puts "Unable to delete #{pid}"
      puts "Error: #{e.message}"
      puts e.backtrace
      logger.error "Unable to delete #{pid}: #{e.message}: #{e.backtrace}"
      return nil
    end
  end
end
```

Run task in the workers container
```
bundle exec rake migration:bulk_delete
```
