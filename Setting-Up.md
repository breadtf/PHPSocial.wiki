## Downloading
Installing PHPSocial is easy!
First, [download a release](https://github.com/BreadTeleporter/PHPSocial/releases), or, you can [download the lastest source code](https://github.com/BreadTeleporter/PHPSocial/archive/refs/heads/main.zip)

Then, extract it to your webservers webroot directory (usually `/var/www/html/`)

## Installing PHP

Now you should install PHP if you have not already
### Debian/Ubuntu
`sudo apt install php -y`

### Arch Linux
`sudo pacman -Syy php`

### Fedora
`sudo dnf install php-cli`

If you are using nginx, you may need to add these lines to your `sites-enabled/default` file:


```
location ~ \.php$ {
  fastcgi_split_path_info ^(.+\.php)(/.+)$;
  fastcgi_pass 127.0.0.1:9000;
  fastcgi_index index.php;
  include fastcgi_params;
}
```

## Creating an admin account

Go to your servers IP, you should see the setup page.

Make sure to pick a secure password.

## Creating an admin account (pre-1.2.3)

Create an account (pick a secure password as this will be the admin account)

In the `/db/login.json` file, change `admin` from `false` to `true` to make your account an administrator.

(Note: In future releases there may be a setup guide to make this step easier.)

(Note: You will have to log out and log back in for the changes to apply.)

## Configuring

Go to the `config.php` file and change the settings to your liking (Bug: adminEnabled currently does not work. (Fixed in 1.2.1))

If you want to install a custom theme, see the [Custom Themes](https://github.com/BreadTeleporter/PHPSocial/wiki/Custom-Themes) page.

Congrats! You've now installed PHPSocial!