I wrote a very basic Ruby script to help you migrate from 1.3 to 1.4. Change `influxdb_path` if you're not using the default one.

```ruby
require "fileutils"

influxdb_path = "/var/lib/influxdb"

Dir.chdir(influxdb_path)
dbs = Dir.glob("data/*")
dbs.each do |db|
  puts "Found this DB: #{db}"
  rps = Dir.glob(db+"/*")
  puts "with these rps: #{rps}"

  rps.each do |rp|
    shds = Dir.glob(rp+"/*")
    ids = shds.map {|s| s.match(/\/(\d+)$/)[1]}
    idxs = shds.map {|s| s + "/index"}
    puts "Deleting indexes for #{rp}"
    FileUtils.rm_r(idxs, force: true)
    puts "Regenerate indexes"
    shds.each do |s|
      cmd = "influx_inspect inmem2tsi -datadir #{influxdb_path}/#{s} -waldir #{influxdb_path}/#{s.gsub(/^data/, "wal")}"
      puts "Running #{cmd}"
      res = `#{cmd}`
      puts res
    end
  end
end
```