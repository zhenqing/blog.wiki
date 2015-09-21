# Preview
JS widget is widely used in websites. I'd like to list several examples and analyze them.
## zergnet

    <div class="atl-ad">
    	<div id="zergnet-widget-13737" style="text-align:center;">
	    <a href="http://www.zergnet.com/?w=13737" target="_blank"><b>ZergNet</b></a>
	</div>

				<script language="javascript" type="text/javascript">
				(function() {
				var zergnet = document.createElement('script');
				zergnet.type = 'text/javascript'; zergnet.async = true;
				zergnet.src = 'http://www.zergnet.com/zerg.js?id=13737'
				var znscr = document.getElementsByTagName('script')[0];
				znscr.parentNode.insertBefore(zergnet, znscr);
				})();
				</script>
    </div>

## disqus

    <div id="disqus_thread"></div>
    <script type="text/javascript">
    /* * * CONFIGURATION VARIABLES * * */
    var disqus_shortname = 'xxx';

    /* * * DON'T EDIT BELOW THIS LINE * * */
    (function() {
        var dsq = document.createElement('script'); dsq.type = 'text/javascript'; dsq.async = true;
        dsq.src = '//' + disqus_shortname + '.disqus.com/embed.js';
        (document.getElementsByTagName('head')[0] || document.getElementsByTagName('body')[0]).appendChild(dsq);
    })();
    </script>
