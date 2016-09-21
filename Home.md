<script type="text/x-mathjax-config">
MathJax.Hub.Config({
  tex2jax: {inlineMath: [['$','$'], ['\\(','\\)']]}
});
</script>
<script type="text/javascript" async src="path-to-mathjax/MathJax.js?config=TeX-AMS_CHTML"></script>

## rsMap3D (Reciprocal Space Mapping in 3D)

### Overview
As techniques for collecting X-Ray Scattering data advance, larger datasets, covering wider ranges of both Q & E will be collected.  Along with covering a wider range of space, these datasets will be collected much faster.  With this in mind, better tools are needed to provide more insight into the data in a shorter time.  rsMap3D is a tool that is meant to assist in providing users with a better look at the data in a timely fashion.
The main goal of rsMap3D is to provide a means of processing a series of images collected on an X-Ray Diffractometer/Spectrometer, converting the position of each pixel on a detector to it's corresponding value of $vec{q}$

![equation](http://www.sciweavers.org/tex2img.php?eq=1%2Bsin%28mc%5E2%29&bc=White&fc=Black&im=jpg&fs=12&ff=arev&edit=)