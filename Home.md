<html>
<body>
<!--StartFragment--><h1 data-pm-slice="1 1 []"><span>VIC Model Post Analysis - Wiki Home</span></h1><p><span>Welcome to the </span><span><strong>Post Analysis Toolkit</strong></span><span> for the VIC Model. This wiki provides detailed documentation on using and customizing the post-processing scripts for multi-scenario hydrological analysis.</span></p><div><hr></div><h2><span>📁 Overview</span></h2><p><span>This toolkit allows users to:</span></p><ul data-spread="false"><li><p><span>Run </span><span><strong>routed discharge validation and comparison</strong></span></p></li><li><p><span>Conduct </span><span><strong>individual lake analysis</strong></span><span> with visualizations</span></p></li><li><p><span>Compare scenarios across various timeframes</span></p></li></ul><p><span>The tools assume a VIC model output structure and support both daily and hourly simulations.</span></p><div><hr></div><h2><span>📂 Modules</span></h2><h3><code><span><a disabled="true">post_analysis.py</a></span></code></h3><p><span>This is the </span><span><strong>main script</strong></span><span>:</span></p><ul data-spread="false"><li><p><span>Handles command-line input</span></p></li><li><p><span>Determines which analyses to run (route, lake)</span></p></li><li><p><span>Delegates work to submodules</span></p></li></ul><h3><code><span><a disabled="true">post_analysis_variable.py</a></span></code></h3><p><span>Supports:</span></p><ul data-spread="false"><li><p><span>Argument parsing</span></p></li><li><p><span>Scenario detection</span></p></li><li><p><span>Time range, lake grid mapping, and timestep extraction from global files</span></p></li></ul><h3><code><span><a disabled="true">post_analysis_route.py</a></span></code></h3><p><span>Performs routed discharge analysis:</span></p><ul data-spread="false"><li><p><span>Discharge validation against observed data</span></p></li><li><p><span>FDC and peakflow hydrograph comparison</span></p></li><li><p><span>Rechard-Baker flashiness index</span></p></li><li><p><span>Scenario scatter comparisons</span></p></li></ul><h3><code><span><a disabled="true">post_analysis_lake.py</a></span></code></h3><p><span>Handles lake grid analysis:</span></p><ul data-spread="false"><li><p><span>Lake depth boxplots</span></p></li><li><p><span>Scatter plots vs. precipitation</span></p></li><li><p><span>Year-wise time series plots</span></p></li><li><p><span>Hydrological flux visualization</span></p></li><li><p><span>Optional geographic mapping</span></p></li></ul><div><hr></div><h2><span>📌 Usage</span></h2><p><span>Run from command line with flexible flags:</span></p><pre><code><span># Run both route and lake analysis
python post_analysis.py -r -l

# Run lake analysis for specific grids
python post_analysis.py -l l=96044,82218

# Restrict analysis time window
python post_analysis.py -r t=2006-2015</span></code></pre><div><hr></div><h2><span>📋 Flags &amp; Parameters</span></h2>
Flag | Description
-- | --
-r | Route discharge analysis
-l | Lake grid analysis
1 / 0 | Refresh result folders
l=<grid_id> | Specific lake grid(s)
ts=<int> | Time step in hours (default: 24)
t=YYYY-YYYY | Time window override
-g | Growing season filter (April–Oct, inactive)
-h, help | Show intro guide

<div><hr></div><h2><span>👤 Author</span></h2><p><span>Developed by </span><span><strong>DK</strong></span><span> (2025)</span><br><span>For support, reach out via project issues or pull requests.</span></p><!--EndFragment-->
</body>
</html>