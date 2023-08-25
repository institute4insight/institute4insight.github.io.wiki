The University requires that departments keep their servers protected from the Internet behind the GSU firewall. This has a few consequences:

1. When off-campus, users need to connect to the GSU VPN https://technology.gsu.edu/technology-services/cybersecurity/virtual-private-network/

2. The hostname 'arc.insight.gsu.edu' can only be resolved when in the GSU network (on-campus or VPN). However, some web browser are stubborn, e.g. Safari is known to fail resolving the hostname. Also, if you select a customer DNS server like Google's 8.8.8.8. Use the IP address 10.230.100.254 instead of the hostname "arc.insight.gsu.edu" (everything else in the URL must be the same)

3. Use of a self-signed certificate. The simple "s" in "https://" involves a number of processing steps and exchanges between multiple servers  on the Internet to establish the connection between your browser and the site. While publicly accessible web sites can use publicly verified certificates for data encryption, servers behind firewalls need to use self-signed certificate. They offer the same level of security. Regretfully though, many web browser make it very difficult of users to visit sites with self-signed certificates.

If you're experiencing issues try this:

1. Use Google Chrome or Firefox. Don’t use Safari on Mac or Edge on Windows
2. Navigate to [http://arc.insight.gsu.edu](http://arc.insight.gsu.edu)
3. If that doesn’t work, navigate to [http://10.230.100.254](http://10.230.100.254)
You should see a page like this:
![ARC Front Page](https://github.com/institute4insight/institute4insight.github.io/blob/master/assets/images/arc_front_page.png)

4. Try to navigate to [https://arc.insight.gsu.edu:8000/](https://arc.insight.gsu.edu:8000/)
5. Alternatively try [https://10.230.100.254:8000/](https://10.230.100.254:8000/) You may see a screen like this when you visit for the first time. This is a page your web browser creates. It might look different for your browser.
![Warning Page in Browser](https://github.com/institute4insight/institute4insight.github.io/blob/master/assets/images/browser-self-signed-warning.png)
6. Click on the “Advanced” button and read the fine print. The browser will offer you to visit the actual site…but it’s often hidden in the text.