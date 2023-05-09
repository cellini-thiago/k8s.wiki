<pre><code>[F8080038@azrlnx0373 ~]$ az login
To sign in, use a web browser to open the page https://microsoft.com/devicelogin and enter the code AYSXCP5SV to authenticate.

[F8080038@azrlnx0373 ~]$ az account set --subscription 76668adf-4363-4051-8c69-7114fe884c92
COLETAR O NUMERO DA "SUBSRIPTION" ACIMA NO CONTAINER REGISTRY

[F8080038@azrlnx0373 ~]$ az acr scope-map update -n mdmprd-scope -r acrcorpsharedeng  --add-repository mdmprd/impact23/cmdb/admin content/delete content/read content/write metadata/read metadata/write

[F8080038@azrlnx0373 ~]$ az acr scope-map update -n mdmprd-scope -r acrcorpsharedeng  --add-repository mdmprd/impact23/cmdb/mysqld-exporter content/delete content/read content/write metadata/read metadata/write

[F8080038@azrlnx0373 ~]$ az acr scope-map update -n mdmprd-scope -r acrcorpsharedeng  --add-repository mdmprd/impact23/cmdb/maxctrl-exporter content/delete content/read content/write metadata/read metadata/write \</code></pre>

#### LISTAR TODAS IMAGES;

<pre><code>[F8080038@azrlnx0373 ~]$ az acr scope-map list --registry acrcorpsharedeng --resource-group rg-br-engshared-shared-aks</code></pre>