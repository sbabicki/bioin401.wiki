# Resources
- http://www.rstudio.com/products/shiny/download-server/
- http://rstudio.github.io/shiny-server/latest/
- https://www.digitalocean.com/community/tutorials/how-to-add-swap-on-centos-6

---- 

# 1) Install R
<pre><code>
$ sudo yum update
$ sudo yum install R
</code></pre>

# 2) Install Shiny library
<pre><code>
$ sudo su - \
  -c "R -e \"install.packages('shiny', repos='http://cran.rstudio.com/')\""
</code></pre>

# 3) Install other libraries necessary for the app
<pre><code>
$ sudo su - \
  -c "R -e \"install.packages('gplots', repos='http://cran.rstudio.com/')\""
</code></pre>

# 4) Install shiny server
<pre><code>
$ wget http://download3.rstudio.org/centos-5.9/x86_64/shiny-server-1.3.0.403-rh5-x86_64.rpm
$ sudo yum install --nogpgcheck shiny-server-1.3.0.403-rh5-x86_64.rpm
</code></pre>

# 5) Set up default config file + examples
<pre><code>
$ sudo /opt/shiny-server/bin/deploy-example default
</code></pre>

# 6) Add app files
<pre><code>
$ cd /srv/shiny-server/
$ git clone https://github.com/sbabicki/bioin401
</code></pre>

# 7) Edit permissions in the app folder if png or pdf devices are used
<pre><code>
$ sudo chmod 757 -R /srv/shiny-server/bioin401/
</code></pre>

# 8) Start the shiny server
<pre><code>
$ sudo start shiny-server
</code></pre>

----

# Other useful commands: 
#### Access server
<pre><code>
$ ssh do-shiny-1
</code></pre>

#### Check the IP Adress for the server
<pre><code>
$ curl -s checkip.dyndns.org | sed -e 's/.*Current IP Address: //' -e 's/<.*$//'  
</code></pre>

#### Starting, restarting, and stopping the shiny server
<pre><code>
$ sudo start shiny-server
$ sudo restart shiny-server
$ sudo stop shiny-server
</code></pre>

#### Check the status of the server
<pre><code>
$ status shiny-server
</code></pre>

# Important files/locations
#### Config file used to run server 
/etc/init/shiny-server.conf

#### Customizable config file, contains info on directory and port used
/etc/shiny-server/shiny-server.conf

#### Default directory used, specified in config file 
/srv/shiny-server/

#### Default directory for log files
/var/log/shiny-server/

#### IP
http://107.170.146.233/bioin401

