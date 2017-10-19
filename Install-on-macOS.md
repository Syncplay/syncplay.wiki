These instructions work with Syncplay v1.5.0 RC1 on macOS 10.10+.

<ol>
<li> Download the latest release of Syncplay for macOS from <a href="http://syncplay.pl/Syncplay_1.5.0_RC1.dmg">http://syncplay.pl/Syncplay_1.5.0_RC1.dmg</a>.</li>
<li>Open the downloaded .dmg file.</li>
<li>Drag the <b>Syncplay</b> icon on the <b>Applications</b> folder.<br/><br/>
<img src="http://www.albertosottile.it/syncplay/images/drag.png" width="300"></li>
</ol>

### If you want to use Syncplay with VLC:
<ol>
<li>Press Ctrl on your keyboard and click on the <b>Install in VLC</b> script, then click <b>Open</b><br/><br/>
<img src="http://www.albertosottile.it/syncplay/images/vlc_ctrl_click.png" width="400"></li><br/>
<li>Click <b>Open</b> in the dialog that pops up.<br/><br/>
<img src="http://www.albertosottile.it/syncplay/images/vlc_ctrl_open.png" width="400"></li><br/>
<li>Close the Terminal window after the installation of the VLC script has finished.</li>
</ol>

### If you want to use Syncplay with mpv, just proceed to the next steps.

<ol>
<li>Open your <b>Applications</b> folder, then press Ctrl on your keyboard and click on the <b>Syncplay</b> app.<br/><br/>
<img src="http://www.albertosottile.it/syncplay/images/sync_ctrl_click.png" width="800"></li><br/>
<li>Click <b>Open</b> in the dialog that pops up. Syncplay should open.<br/><br/>
<img src="http://www.albertosottile.it/syncplay/images/sync_ctrl_open.png" width="400"></li>

You only have to do this the first time Syncplay is opened on your system. From now on, you are all set to use Syncplay with your favorite media player.

### Troubleshooting

<strong>""You are running version 0.2.8 of the Syncplay interface module for VLC, but Syncplay is designed to run with version 0.3.3 and above""</strong>

<em>The problem is that the syncplay.lua file goes to /Applications instead of /Applications/VLC.app/Contents/MacOS/share/lua/intf/ - please manually copy the file from the /Applications folder to the /intf folder.</em>
