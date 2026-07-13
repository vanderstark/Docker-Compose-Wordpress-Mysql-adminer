Create a base folder under /home to hold a WordPress + MySQL Docker stack, with separate subfolders for database data persistence and application source code.


sudo mkdir -p /home/aplikasi

sudo mkdir -p /home/aplikasi/mysql_data

sudo mkdir -p /home/aplikasi/wordpress


/home/aplikasi/mysql_data : Persistent storage for MySQL database files (mounted as a volume so data survives container restarts/removal)

/home/aplikasi/wordpress : WordPress application/UI-UX source files (themes, plugins, uploads, core files)
