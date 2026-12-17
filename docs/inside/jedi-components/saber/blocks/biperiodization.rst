.. _biperiodization:

Biperiodization Block
=====================

The Biperiodization outer block takes a rectangular regional domain and creates an
extension zone around the domain. Fields on the regional domain are then extended into
the extension zone in such a way as to make the fields periodic so they can be more
easily and appropriately decomposed into their Fourier components. With a rectangular
domain, sine and cosine functions represent the Fourier components.

This block implements the SEAM method ("Symmetric Extension And Mixing"), not published but described 
here: https://github.com/benjaminmenetrier/biperiodization/blob/develop/biperiodization.pdf

<MORE DETAILS COMING SOON>

.. code-block:: yaml

    saber outer blocks:
    - <inner outer-blocks>
    - saber block name: Biperiodization
      biperiodization:
        x inner extension: 7
        y inner extension: 5
        x outer extension: 7
        y outer extension: 5
        # (optional) inner partitioner: <string>
        # (optional) mixing size: <int/size_t>
        # (optional) mixing scale: <double>
        # (optional) boyd scale <double>
    - <'outer' outer-blocks>
