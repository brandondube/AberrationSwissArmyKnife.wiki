# Test cases: Diffraction limited pupil

This page displays tests of the output for diffraction limited imaging.

An aberration-free circular pupil should produce a point spread function that is a Bessel J1, or Jinc function. `Jinc(x)` is analogous to `Sinc(x),` but decays around the central lobe more quickly.

## Pupil

A diffraction limited pupil should be rendered as a circular disk of any amplitude (but, by convention 1) against a background of zeros.

## Point Spread Function

The Jinc function has its first zero at `1.22 * λ * fno` where λ is the wavelength of light, and fno is the f number of the lens.  We expect to find this condition (or as near it as sampling allows) for a given input.  We should also be able to vary wavelength or f number and still get a perfect fit to the PSF (i.e. our test case doesn't pass coincidentally).

## MTF

The MTF of a diffraction limited system is equal to `(2/π)[ArcCos(s) - s * Sqrt(1 - s^2)]`, where s is the normalized spatial frequency, `f/(λ*N)` where f is frequency, and N the number of frequencies.  We expect to find this behavior in our model, again for a variety of f number and wavelength combinations.