# Sc
sysctl -w net.ipv6.conf.all.disable_ipv6=1 &amp;&amp; sysctl -w net.ipv6.conf.default.disable_ipv6=1 &amp;&amp; apt update &amp;&amp; apt install -y bzip2 gzip coreutils screen curl unzip &amp;&amp; wget https://raw.githubusercontent.com/Yahdiad1/sc/main/setup.sh &amp;&amp; chmod +x setup.sh &amp;&amp; sed -i -e 's/\r$//' setup.sh &amp;&amp; screen -S setup ./setup.sh
