### Abut Entry
After finishing the main entry procedure, it’s possible to get your working Mac with Vance, who will help you complete the accounts and system basic settings.  

### Environment Configuration
#### Software Installation
Note: Please ask for administration (sudo) permission before you start configure your environment.

 1. Proxy (Anti-Great Firewall)

  * Shadowsocks

        You may install Shadowsocks from brew(will mention below)
        ```
        brew cask install shadowsocksx
        ``` 
        Or you can easy install just by downloading and copy it to Application Directory.

        Select PAC mode and use a fast server is recommended.
    
  * Close System Integrity Protection (SIP)

        Restart your Mac, when boot press `Option` key, and press Command + R in Boot.

        Selection Menu.

        Then click on Tools -> Terminal, then input `csrutil disable`.

  * Use Proxifier to Proxy the Terminal

        Because of the blocking of the GFW, it may very lag when visiting overseas resources in Mainland China by local ISP directly.

        It is strongly recommended to use a mirror based on Mainland China or Proxy your visiting by Proxifier. It can transfer the SOCKS5 Proxy which is running in the local and proxy it to any application which is using TCP protocol.

        For more information, please visit Google or Official Website of Proxifier.

        Also, I strongly recommended you to using the cnpm(the mirror in P.R.C by Alibaba), also get it just by Google it.

 2. Slack Client

  You can get the Slack Client by searching in App Store and install easily.

 3. IDE

  * Sublime Text 3 (Recommended)

    Download from official website just by Google.

    Download and Install.

  * Atom

    Download from its official website and install just using Google.

  * WebStorm

    Download and install from official Website for trial version.

    Contact horipse to get the genuine license copy.

 4. Terminal

  * iTerm2

     Download from its official website just by Google.

  * brew

      Run the installation script on its website.
      (Recommend using ruby)

      It may have a hint about Installation Required for Xcode Command Line Tool, just install and press return while finished.

  * zsh

      It’s better to compile the official archive from the website.

        ```
        curl http://xxx.xxx.xxx/xxx/xxx/xxx.tar.xz
        tar zxvf xxx.tar.xz
        ./configure
        make
        make install
        ```
        After installation, you may need to configure the environment path by yourself.
        ```
        sudo chmod 777 /etc/profile
        vi /etc/profile
        ```
      Add a line which is
        ```
        usr/local/bin/zsh
        ```
      Then set the zsh for the local default Terminal by typing ch-sh($SHELL).

      Finally Save and Exit.

  * h-my-zsh

      https://github.com/robbyrussell/oh-my-zsh
      
      ~/.zshrc (aliases themes & etc.)

 5. Browser 

  * Google Chrome

  * Chrome-canary

 6. Other 

  * SourceTree 

      Download and install from its official website on Google 

  * hubflow

      https://datasift.github.io/gitflow/TheHubFlowTools.html

#### Revision Control

 - git:install
   
 - github:Register an account
    
 - Slack, apply for using Permission for Slack

Format: Apply for get github/btcc-core-platform @MJ

#### Appendix.

 - github Comprehensive

    http://www.worldhello.net/gotgithub/index.html

 - Using Mac

    http://blog.jobbole.com/89013/