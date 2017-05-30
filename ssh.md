#### SSH through HTTP proxy
Put these lines in .ssh/config:

    Host bitbucket.org
        user zongwenbo
        proxycommand corkscrew <proxy_ip> <proxy_port> %h %p  ~/.git-proxy.auth