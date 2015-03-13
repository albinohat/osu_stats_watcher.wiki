## Table of Contents

<ul type="none">
	<li>1. <a href="#1">Overview</a></li>
	<li><ul type="none">
		<li>1.1. <a href="#1.1">Download Links</a></li>
		<li><ul type="none">
			<li>1.1.1. <a href="#1.1.1">Python Scripts</a></li>
			<li>1.1.2. <a href="#1.1.2">Standalone Executable</a></li>
		</ul></li>
	</ul></li>
	<li>2. <a href="#2">Dependencies</a></li>
	<li><ul type="none">
		<li>2.1. <a href="#2.1">osu!apy</a></li>
	</ul></li>
	<li>2. <a href="#3">Configuration</a></li>
	<li><ul type="none">
		<li>3.1. <a href="#3.1">Example Configuration File</a></li>
		<li>3.1. <a href="#3.1">Configuration File Attributes</a></li>
	</ul></li>
	<li>4. <a href="#4">Usage</a></li>
	<li><ul type="none">
		<li>4.1. <a href="#4.1">Syntax & Command-line Options</a></li>
		<li>4.2. <a href="#4.2">OBS Integration</a></li>
		<li><ul type="none">
			<li>4.2.1. <a href="#4.2.1">OBS Picture Tutorial</a></li>
		</ul></li>
		<li>4.3. <a href="#4.3">osu! Stats Updater</a></li>
	</ul></li>
</ul>

## <a name="1"></a> 1. Overview

osu! Stats Watcher makes calls to the [osu!api](https://github.com/peppy/osu-api/wiki) using <a href="#2.1">osu!apy</a> in order to write player stats to text files. The stats can then be displayed on a livestream using Open [Broadcaster Software (OBS)](https://obsproject.com/).

### <a name="1.1"></a> 1.1. Download Links

This section contains download links for osu! Stats Watcher as both a Python script and as a standalone executable. If the download links do not work automatically, right-click and choose save-as.

<a name="1.1.1"></a> Python Scripts **([Python](https://www.python.org/downloads/) and <a href="#2.1">osu!apy</a> required)** 

Version 2.7 - [Download](https://github.com/albinohat/osu_stats_watcher/blob/master/src/2.7/osu_stats_watcher.py?raw=true)  
Version 3.4 - [Download](https://github.com/albinohat/osu_stats_watcher/blob/master/src/3.4/osu_stats_watcher.py?raw=true) 

<a name="1.1.2"></a> Standalone Executable (Windows) - [Download](https://github.com/albinohat/osu_stats_watcher/blob/master/bin/osu_stats_watcher.exe?raw=true)

You **should not** need to ever manually download the updater scripts of executables, but they are available in the repo if needed. ;)

## <a name="2"></a> 2. Dependencies

If you are running the Python script rather than the bundled executable, you will need the following module.

### <a name="2.1"></a> 2.1. osu!apy

Full documentation is in the [wiki](https://github.com/albinohat/osu-apy/wiki).

## <a name="3"></a> 3. Configuration

osu! Stats Watcher uses a JSON-formatted configuration file to modify its behavior and output.

### <a name="3.1"></a> 3.1. Example Configuration File

You can download this example configuration file [here](https://raw.githubusercontent.com/albinohat/osu_stats_watcher/master/etc/example_config.json).

    {  
        "api_key": "0000000000000000000000000000000000000000",  
        "username": "albinohat",  
        "save_dir": "D:/foo/bar",  
        "gametype": 0,  
        "stats_refresh": 10,  
        "stats_file": "osu_stats.txt",  
        "diff_refresh": 10,  
        "diff_improve_file": "improve.txt",  
        "diff_degrade_file": "degrade.txt"  
    }

### <a name="3.2"></a> 3.2. Configuration File Attributes

All configuration file entries are required. osu! Stat Watcher will not run if there are missing or invalid attributes in the configuration file. 

`api_key` - An alpha-numeric string given to developers to authenticate their identities when using the osu! API. NEVER give this to anyone. When using this code or the [osu!api](https://github.com/peppy/osu-api/wiki) directly, avoid putting your API Key directly in your code. You can request an API key for your osu! account [here](https://osu.ppy.sh/p/api).  
`username` - The username you wish to look up stats for.  
`save_dir` - the directory where you will wish to save the output text files.  
`gametype` - The gametype to get stats for. (0 = osu!, 1 = Taiko, 2 = CtB, 3 = osu!mania, Default = 0)  
`stats_refresh` - How often the osu!api should be queried for player stats. Must be >= 10.  
`stats_file`    - The file in which to store player stats.  
`diff_refresh`  - How long to keep changes in stats (+/- In rank, pp, accuracy) before removing them from the diff files. Must be < stats_refresh.  
`diff_improve_file` - The file in which to store stat improvements. (+ In rank, pp, accuracy)  
`diff_degrade_file` - The file in which to store stat degradations. (- In rank, pp, accuracy)

## <a name="4"></a> 4. Usage

This section covers both how to run osu! Stats Watcher as well as how to integrate it with Open Broadcaster Software (OBS).

### <a name="4.1"></a> 4.1. Syntax & Command-line Options

    osu_stats_watcher [options] config_file

Options  
`-h | --help` - Prints out this help."  
`-u | --update` - Checks for a new version of OSW to download."
`-v | --version` - Prints out the version you are using."  
`--no-stdout` - Changes in stats won't be sent to STDOUT.
`--no-diff` - Changes in stats won't be updated in separate text files. Stat-only mode."
`--test-diff` - Writes dummy data to the diff files for OBS testing and exits."

`config_file` - The JSON-formatted file containing the settings for the script.

### <a name="4.2"></a> 4.2. OBS Integration

Adding real-time stats to a livestream using OBS is as simple as ①, ②, ⑨! All you need to do after running osu!  Stats Watcher is add text to your osu! scene in OBS and select the output text files as the text sources.

### <a name="4.2.1"></a> 4.2.1. OBS Picture Tutorial

I put together a super quick tutorial for adding the text to your stream in OBS using my current OBS scene.

**Adding a text source in OBS (Repeat this process for the diff files as well)**  
<img src="http://puu.sh/dGJIB.jpg"/>

**Selecting the text file for the source**  
<img src="http://puu.sh/dGJZK.png"/>

### <a name="4.3"></a> 4.3. osu! Stats Updater

As of version 0.6.1, you can update your osu! stats watcher from directly within the script itself. You can do so using the -u or --update options. This will download the updater is needed and then download a new version if one is available replacing your old copy.