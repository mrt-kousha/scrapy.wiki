GOD BLESS ME :D
Please use it in the right way.

## NOTE THAT:
Before this tutorial, go ahead to get acquainted with the scrapy documentations.

		SCRAPY DOCUMANTATION: "https://doc.scrapy.org/en/latest/"

This isn't scrapy tutorial


1.You must install the nc program and Tor service on your GNU Linux operating system
			After that and change /etc/tor/torrc, add
			control port and password to it.
			install privoxy for having HTTP and HTTPS over torSOCKS5


UBUNTU GUIDE:
	you need add two directive to /etc/tor/torrc file:

	`ControlPort 9051`
	`HashedControlPassword **hash`
	

	You can use this command to hide the password you need:
	
	`tor --hash-password yourpassword`
	
	
	you will see a string like this : `16:C27F9535B4F417F96064BD3762593271BA9B883AAC42888CFB86B0EBA7`

	Copy this text and place it instead of the **hash in front of the `HahedControlPassword` directive
	
	restart Tor service

        `sudo systemctl restart tor`

	Now the TorService is waiting for your command Sir!:D

	and then open Tor.py in middleware section,

	Find the line containing this command

		`os.system("""(echo authenticate '"yourpassowrd"'; echo signal newnym; echo quit) | nc localhost 9051""")`
	
	and replace yourpassword with your yourpassword :D





2.After installing and preparing the tools we create scrapy project, I changed the project structure for more training and more efficiency and ease of training

	changes : 
		mkdir middlewares
		mv middlewares.py -> middlwares/
		
		mkdir pipelines
		mv pipelines.py -> pipelines/


		finall structure:

		└── tutorial
		    ├── scrapy.cfg
		    └── tutorial
			├── __init__.py
			├── items.py
			├── middlewares
			│   ├── middlewares.py
			│   └── Tor.py
			├── pipelines
			│   └── pipelines.py
			├── __pycache__
			├── settings.py
			└── spiders
			    ├── __init__.py
			    └── __pycache__


change settings.py: uncomment DOWNLOADER_MIDDLEWARES section and add Tor middleware address
 like this:

	`DOWNLOADER_MIDDLEWARES = {`
	   `'tutorial.middlewares.Tor.TorMiddleware': 100,	`
	`}`

we need one more thing in settings.py set HTTP_PROXY variable,
	
	`HTTP_PROXY = 'http://127.0.0.1:8118'`

run test_ip spider to see how your ip


Good Luck
