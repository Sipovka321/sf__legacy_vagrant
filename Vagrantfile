Vagrant.configure("2") do |config|
  config.vm.box = "bento/centos-6"
  
  config.vm.provider "virtualbox" do |vb|
    vb.memory = "1024"
    vb.cpus = 1
  end
  
  config.vm.network "forwarded_port", guest: 5432, host: 5432
  
  config.vm.provision "shell", inline: <<-SHELL
    echo "=== Установка необходимых репозиториев ==="
    rpm -Uvh https://dl.fedoraproject.org/pub/epel/epel-release-latest-6.noarch.rpm
    
    echo "=== Обновление системы ==="
    yum update -y
    
    echo "=== Установка PostgreSQL 8.4 ==="
    yum install -y postgresql84 postgresql84-server
    
    echo "=== Инициализация базы данных ==="
    service postgresql-8.4 initdb
    
    echo "=== Настройка конфигурации ==="
    sed -i "s/#listen_addresses = 'localhost'/listen_addresses = '*'/g" /var/lib/pgsql/8.4/data/postgresql.conf
    echo "host all all 0.0.0.0/0 trust" >> /var/lib/pgsql/8.4/data/pg_hba.conf
    
    echo "=== Запуск PostgreSQL ==="
    chkconfig postgresql-8.4 on
    service postgresql-8.4 start
    
    echo "=== Проверка установки ==="
    /usr/pgsql-8.4/bin/psql -U postgres -c "SELECT version();"
    
    echo "=========================================="
    echo "PostgreSQL 8.4 успешно установлен!"
    echo "=========================================="
  SHELL
end