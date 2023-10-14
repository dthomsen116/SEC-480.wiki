# [Lab Documentation](https://github.com/dthomsen116/SEC-480/blob/main/Lab%20Docs/Lab%203.1%20Single%20Port%20Tunneling.pdf)

## Steps

### Create a forward tunnel

This is relatively simple and relies on the creation of a webserver as well as utilization of SSH command flags. First, on box one (rocky), I opened a webserver with a simple index file and used `python3-m http.server 6789`. Then using the SSH command `ssh -N -L 0.0.0.0:6789:10.0.17.200:6789 david.thomsen@cyber@10.0.17.200` after this forward tunnel is created the web content can be curled from box two (kali).

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/4ccfed4c-1e80-4f37-8de1-41deb0e42d6c)

### Create the reverse tunnel

This is very similar to the forward tunnel however, rather than using the SSH flags, we SSH to B1 and open up a reverse shell that is caught on B2. 

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/e5b825e1-ef3a-4da1-9d5b-4de05e4c5a94)

### SSH tunnel utilizing a passwordless user

The next part is where it begins to get a bit confusing but I will try to keep it simple. We have to make a passwordless temp SSH user, that SSH's using its public key from B2. After this, we can SSH from B1 to B2 using an even longer SSH command ( `ssh -o StrictHostKeyChecking=no -T -R 7000:localhost:6789 temp@10.0.17.74 -i temp` ) that creates a tunnel using the passwordless user's account. 

![image](https://github.com/dthomsen116/SEC-480/assets/71229951/bc705cce-e674-4c73-ab53-51ece9a02463)

