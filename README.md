# EXPT-6-Simulation-of-Multirate-DSP-using-Decimation-and-Interpolation

# AIM: 

# To perform and verify Multirate-DSP-using-Decimation-and-Interpolation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 

clc;
clear;
close;

// Generate original signal
n = 0:%pi/50:2*%pi;
x = sin(%pi*n);

// Get downsampling and upsampling factors
M = input("Enter the downsampling factor M: ");
L = input("Enter the upsampling factor L: ");

// Downsampling
downsampling_x = x(1:M:length(x));

disp(x, "Input signal x(n) = ");
disp(downsampling_x, "Downsampled Signal = ");

// Plot original and downsampled signals
figure(1);

subplot(2,1,1);
plot2d3(1:length(x), x);
xtitle("Original Signal");

subplot(2,1,2);
plot2d3(1:length(downsampling_x), downsampling_x);
xtitle("Downsampled Signal");

// Upsampling
upsampling_x = zeros(1, L*length(x));

for i = 1:length(x)
    upsampling_x(1, L*i) = x(i);
end

disp(x, "Input signal x(n) = ");
disp(upsampling_x, "Upsampled Signal = ");

// Plot original and upsampled signals
figure(2);

subplot(2,1,1);
plot2d3(1:length(x), x);
xtitle("Original Signal");

subplot(2,1,2);
plot2d3(1:length(upsampling_x), upsampling_x);
xtitle("Upsampled Signal");

# OUTPUT: 

<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/698ed7ca-0124-438c-baf3-12588c42ae30" />

# RESULT: 
Thus the Multirate-DSP-using-Decimation-and-Interpolation using python was performed and verified.
