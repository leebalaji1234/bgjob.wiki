        wget http://download.redis.io/releases/redis-stable.tar.gz

	tar xzf redis-stable.tar.gz

	cd redis-stable

	make
	make test
	sudo make install
	cd utils
	sudo ./install_server.sh
	sudo service redis_6379 start
	sudo service redis_6379 stop