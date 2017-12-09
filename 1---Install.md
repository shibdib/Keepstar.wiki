

You must have an application registered on the EVE developer site. https://developers.eveonline.com/

You must have a bot registered on the Discord developer site (Can be a Firetail install if you're using that). https://discordapp.com/developers/applications/me

**Your Callback/Redirect URL will be whatever your domain is followed by /auth/**

Actual Installation
-

Step 1 - This requires a web server, I will not be covering how to install apache and/or php. Google how to install a LAMP stack and it will get you everything you need to get started.

## Example apache2 config

 ```   <VirtualHost *:80>      
       ServerAdmin admin@mambaonline.org      
       ServerName discord.mambaonline.org     
       DocumentRoot /var/www/discord/EVE-Discord-Auth/public    
       ErrorLog ${APACHE_LOG_DIR}/error.log     
       CustomLog ${APACHE_LOG_DIR}/access.log combined      
         <Directory /var/www/discord/EVE-Discord-Auth/public>     
                 Options Indexes FollowSymLinks MultiViews     
                 AllowOverride All    
                 Order allow,deny    
                 allow from all     
	 </Directory>    
    </VirtualHost> ```  
