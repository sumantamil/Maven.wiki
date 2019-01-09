### # How to set proxy for maven in setting.xml?

***

Hi Reader...
This tutorial is help to change the proxy for maven. 

## steps:

1.go to "C:\Users\<user>\.m2" location

2.create 'setting.xml' file above mensioned location.

3.`<proxies>

    <proxy>

      <id>optional</id>

      <active>true</active>

      <protocol>http</protocol>

      <username>proxyuser</username>

      <password>proxypass</password>

      <host>165.225.104.32</host>

      <port>9400</port>

      <nonProxyHosts>local.net|some.host.com</nonProxyHosts>

    </proxy>
    
  </proxies>`
`4.`change "hostname" and "port number" according to your need....

5.save it. 

Then your proxy will work...enjoy...