#Random os stuff going on
#
#-resized the root fs and left 4gb for swap at the end
#-ipv6 doesn't work at my place for some reason, blacklisted it in modprobe.d
#
#Dependencies of sorts
apt install libfontconfig1 libfreetype6 libpng12-0 curl git vim postgresql python

#Binary install latest Node LTS, edit for right version.
curl -o /tmp/node-v6.11.1-linux-armv7l.tar.xz -sSL https://nodejs.org/dist/v6.11.1/node-v6.11.1-linux-armv7l.tar.xz
tar xfv /tmp/node-v6.11.1-linux-armv7l.tar.xz -C /tmp
cp -R /tmp/node-v6.11.1-linux-armv7l/* /usr/local

#npm & dependencies
npm i -g npm@latest
npm i -g node-gyp uws

#Got complaints about having to install this manually
npm i sqlite3

#Hackmd dependency fix since it tries to get an x86 prebuilt phantomjs.
#For arm64 use https://github.com/mitghi/phantomjs-2.1.1-arm64
curl -o /tmp/phantomjs_2.1.1_armhf.deb -sSL https://github.com/fg2it/phantomjs-on-raspberry/releases/download/v2.1.1-wheezy-jessie/phantomjs_2.1.1_armhf.deb
sudo dpkg -i /tmp/phantomjs_2.1.1_armhf.deb

#Lorem ipsum installer
cd /home/somewhere
git clone https://github.com/hackmdio/hackmd.git
cd hackmd
bin/setup

#No fckin clue how to DB stuff in sequelize yet
#Changed config.json production db to sqlite & memory
npm run build

#Not really sure what went on, uws complained about architecture
npm rebuild

#Run node, exposed port 3000
node app.js