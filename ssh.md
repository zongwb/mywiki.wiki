#### SSH through HTTP proxy
Put these lines in .ssh/config:

    Host bitbucket.org
        user username
        proxycommand corkscrew <proxy_ip> <proxy_port> %h %p  ~/.git-proxy.auth