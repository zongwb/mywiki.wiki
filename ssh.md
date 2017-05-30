#### SSH through HTTP proxy
Put these lines in .ssh/config:

    Host bitbucket.org
        user zongwenbo
        proxycommand corkscrew lps5.gnb.st.com 8080 %h %p  ~/.git-proxy.auth