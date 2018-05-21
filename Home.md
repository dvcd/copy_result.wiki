For results (including middle results), please use an ansible script copyresult.yml



 make sure configure key login to the root user of log server from current user

    Modify ip address in uploadhosts.ini
    logserver ansible_host=10.69.130.90 ansible_user=root
     Note: logserver is the server to store the result (including middle result), just fill log server's IP into logserver ansible_host.
    Run below command:

    $ ansible-playbook -i hosts.ini copyresult.yml --extra-vars "topdir=/test"

    Note: replace topdir to any directory you want to store the result.
