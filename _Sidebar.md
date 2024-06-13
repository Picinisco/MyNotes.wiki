#include <iostream>
#include <vector>

// Define a structure to hold the filter state
struct LowPassFilter {
    double alpha;
    double previousOutput;

    // Constructor to initialize the filter parameters
    LowPassFilter(double cutoffFrequency, double samplingRate) : previousOutput(0.0) {
        double dt = 1.0 / samplingRate;
        double RC = 1.0 / (2 * 3.14159265358979323846 * cutoffFrequency);
        alpha = dt / (RC + dt);
    }

    // Process a single sample
    double process(double input) {
        double output = previousOutput + alpha * (input - previousOutput);
        previousOutput = output;
        return output;
    }
};

int main() {
    // Example usage
    std::vector<double> signal = {0, 1, 0, 1, 0, 1, 0};  // Input signal
    double cutoffFrequency = 0.1;  // Cutoff frequency in Hz
    double samplingRate = 1.0;  // Sampling rate in Hz

    LowPassFilter filter(cutoffFrequency, samplingRate);
    std::vector<double> filteredSignal;

    for (double sample : signal) {
        filteredSignal.push_back(filter.process(sample));
    }

    // Print the filtered signal
    std::cout << "Filtered Signal: ";
    for (double value : filteredSignal) {
        std::cout << value << " ";
    }
    std::cout << std::endl;

    return 0;
}