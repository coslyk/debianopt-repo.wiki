# Using graphical tools
1. Open "Software & Updates", go to "Other Software" and click "Add...":

![](https://github.com/coslyk/debianopt-repo/blob/master/screenshots/add-repo-1.png?raw=true)

2. Enter `https://dl.bintray.com/debianopt/debianopt buster main`:

![](https://github.com/coslyk/debianopt-repo/blob/master/screenshots/add-repo-2.png?raw=true)

3. Download the [Key File](https://bintray.com/user/downloadSubjectPublicKey?username=bintray)

4. Go to "Authentication" and click "Import Key File...":

![](https://github.com/coslyk/debianopt-repo/blob/master/screenshots/add-repo-3.png?raw=true)

5. Select the key file:

![](https://github.com/coslyk/debianopt-repo/blob/master/screenshots/add-repo-4.png?raw=true)

6. Refresh.

# Using command line
```Bash
echo "deb https://dl.bintray.com/debianopt/debianopt buster main" | sudo tee -a /etc/apt/sources.list
curl -o bintray-public.key.asc https://bintray.com/user/downloadSubjectPublicKey?username=bintray
sudo apt-key add bintray-public.key.asc
```