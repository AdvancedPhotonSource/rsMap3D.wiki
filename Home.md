<style TYPE="text/css">
code.has-jax {font: inherit; font-size: 100%; background: inherit; border: inherit;}
</style>
<script type="text/x-mathjax-config">
MathJax.Hub.Config({
    tex2jax: {
        inlineMath: [['$','$'], ['\\(','\\)']],
        skipTags: ['script', 'noscript', 'style', 'textarea', 'pre'] // removed 'code' entry
    }
});
MathJax.Hub.Queue(function() {
    var all = MathJax.Hub.getAllJax(), i;
    for(i = 0; i < all.length; i += 1) {
        all[i].SourceElement().parentNode.className += ' has-jax';
    }
});
</script>
<script type="text/javascript" src="http://cdn.mathjax.org/mathjax/latest/MathJax.js?config=TeX-AMS-MML_HTMLorMML"></script>
## rsMap3D (Reciprocal Space Mapping in 3D)

### Overview
As techniques for collecting X-Ray Scattering data advance, larger datasets, covering wider ranges of both Q & E will be collected.  Along with covering a wider range of space, these datasets will be collected much faster.  With this in mind, better tools are needed to provide more insight into the data in a shorter time.  rsMap3D is a tool that is meant to assist in providing users with a better look at the data in a timely fashion.
The main goal of rsMap3D is to provide a means of processing a series of images collected on an X-Ray Diffractometer/Spectrometer, converting the position of each pixel on a detector to it's corresponding value of `$$x^2$$` \alpha