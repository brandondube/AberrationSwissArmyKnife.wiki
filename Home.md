# Quality of Life

Several of the classes written in this repository have lengthy names.  One should not waste time typing out unnecessarily long function calls.  Matlab and Octave have a function handle syntax that allow you to effectively make an alias to these functions.  Note that the Matlab runtime (as of R2016b) does not throw an error when you reference a nonexistent function in this manner and fails silently.  The first line `a = ...` below will not throw an error, but the line `myPupil = ...` would.  If you try to use this syntax and get an error, make sure that `AberrationSwissArmyKnife.m` and its companions are visible to Matlab, either in the current folder or on the Matlab path.

```matlab
% yourscript.m
a = @AberrationSwissArmyKnife; % the @ character defines a function handle, it can be used both for an inline function or
p = @PupilPrescription;        % as a reference (alias) to an existing function.

myPupil = p();
mySim = a();
```

# API Usage

This library has been written to have as minimal an API as possible.  The goal is to make scientific computations, not spend time learning software.

AberrationSwissArmyKnife has some publicly available methods, but their use is not necessary if one is interested in plotting.  The plotting modules provided in this library ensure that the necessary computations have been made before plotting.

The AberrationSwissArmyKnife and PupilPrescription classes feature sane defaults in their constructors.  To get off the ground, no inputs are needed.  The first steps to one's own simulation is to provide your own pupil.  This is done through the PupilPrescription class.

In the context of this library, a pupil is abstract and defined by an aberration theory notation, terms within that model, and coefficients matching the terms.  Central obscurations are also implemented for simulating telescopes and catadioptric systems with this feature.

See the PupilPrescription API reference page for details.  At the moment, we will define a pupil with Zernike spherical aberration, which adds the appropriate amount of defocus to minimize the RMS wavefront error.

```matlab
myPupil = p('notation', 'z', 'terms', [8], 'coefficients', [0.1]); % using the p and a aliases from above
mySAK = a('pupil', p);                                             % pupil is the only input that is strictly necessary here
WPlotter.plot3D(mySAK);                                            % we won't use the returns of this function
PSFPlotter.plotSliceXY(mySAK);                                     % or this one

% a plot of the pupil (with zero padding hidden) and PSF appear
```

# Adequate sampling

See the AberrationSwissArmyKnife API reference for details on how to implement what is discussed in this section.

There are generally two types of people who use software.  Those who have slow computers or fear causing prolonged CPU usage or freezes from heavy computation, and those with very powerful computers or a large amount of patience who prefer to perform large sets of computations.  The former may try to aggressively minimize the sampling used, the latter may use excessive sampling.

For PSF and MTF calculation, never reduce the padding below 4 and always use powers of 2.  Factors of 1 and 2 produce aliased PSFs and are unusable.  A factor of 4 produces what some may describe as mild error in the PSF calculation.  A padding factor of at least 8 is recommended.

The default number of samples is 1024.  This will (generally) give sub-micron resolution in the image plane.  512 is also an adequate number, and even 256 is OK for MTF calculation.  In general, the "further" you go from the pupil, the fewer samples you need in it.  More than 2048 samples should never be required, but very slow systems or ones with very long focal lengths will require more sampling.

If you wish to see a high resolution map of the exit pupil, reduce the padding to 1x and increase the sampling.  Do not call `w2psf()` or `psf2mtf()`, as this will cause huge CPU and memory usage.  For example, a 2^14 sampling grid will consume roughly 24GB of ram to build the pupil.  A 2^15 sampling grid will exceed 32GB of memory usage.
