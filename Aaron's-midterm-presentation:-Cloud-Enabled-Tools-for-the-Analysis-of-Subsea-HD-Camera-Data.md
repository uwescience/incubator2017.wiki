Overarching goal: to create a large archive of underwater videos, which can be analyzed in a scalable and repeatable way. A could-based archive is desirable to enable analysis of these data-rich videos including event detection, strength of migration, etc. The scale of the data makes brute force analysis prohibitively time-consuming (it's impossible to watch 8 hours of video/day).  

The data: 12 minute full HD video acquired eight times per day (13 gb each) --> 100 gb/day. The data is currently hosted by Rutgers as .mov and .mp4 files. Benchmarking studies demonstrate that it takes 21-26 min to download one video. This is a scalability problem!  
 
The solution: caching, particularly "content-aware" caching. Meant to be used by machines (scriptable). API extracts video frames as PNG and caches to cloud storage. "Lazycache" utilizes JSON formatting. Can pull metadata without pulling video. On-demand frame extraction. Used many different Google cloud solutions, still determining the optimal solution. Lazycache scales well and is easy to use.   

Next steps: Determine the optimal Google cloud solution. Begin work on image processing. Work on scaling out "workers" in the cloud.
