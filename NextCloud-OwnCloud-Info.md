# Useful links
* [Backing up ownCloud](https://doc.owncloud.com/server/admin_manual/maintenance/backup.html)
* [Deploying ONLYOFFICE with Nextcloud using Docker Compose](https://medium.com/onlyoffice/deploying-onlyoffice-with-nextcloud-using-docker-compose-4a93387cc681)

Follow the instruction in [Deploying ONLYOFFICE with Nextcloud using Docker Compose](https://medium.com/onlyoffice/deploying-onlyoffice-with-nextcloud-using-docker-compose-4a93387cc681) to install and setup nextcloud with OnlyOffice.

To enable Traefik as reverse proxy, modify the nginx section and add the traefik section and create a acme.json file under the directory

        mkdir -p app/traefik
        touch app/traefik/acme.json
        chmod 600 app/traefik/acme.json



