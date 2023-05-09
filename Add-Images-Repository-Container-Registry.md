<pre><code>[F8080038@azrlnx0373 ~]$ az acr scope-map update -n mdmprd-scope -r acrcorpsharedeng  \
--add-repository mdmprd/impact23/cmdb/admin content/delete content/read content/write metadata/read metadata/write \
--add-repository mdmprd/impact23/cmdb/mysqld-exporter content/delete content/read content/write metadata/read metadata/write \
--add-repository mdmprd/impact23/cmdb/maxctrl-exporter content/delete content/read content/write metadata/read metadata/write \</code></pre>