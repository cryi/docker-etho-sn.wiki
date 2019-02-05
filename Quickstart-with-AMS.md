To setup Ether-1 SN/MN ASAP:
1. - `git clone "https://github.com/cryi/AMS.git" etho-sn && cd etho-sn && chmod +x ./ams`
<br>or
   - `wget https://github.com/cryi/AMS/archive/master.zip && unzip -o master.zip && mv ./AMS-master etho-sn && cd etho-sn && chmod +x ./ams`

\# as root or with sudo

2. `./ams --full --user=etho --node=ETHO_SN --auto-update-level=2`
3. Check last lines for node status - `Up About a minute (healthy)` means node is running properly
4. `./ams -i` check again after few minutes to confirm everything is working properly
5. [Proceed with node registration](https://docs.ether1.org/masternodes/installing-uninstalling-ether-1-nodes/setting-up-ether-1-mn-sn#section-8-node-dashboard-verification-process-an-explanation-on-how-to-finalize-the-node-set-up-the-process-on-the-ether-1-website)