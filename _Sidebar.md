#include <Eigen/Dense>
#include <iostream>
#include <vector>

// Function to apply a simple moving average low pass filter
std::vector<double> lowPassFilter(const std::vector<double>& input, int windowSize) {
    int n = input.size();
    std::vector<double> output(n, 0.0);
    Eigen::VectorXd window = Eigen::VectorXd::Zero(windowSize);
    
    for (int i = 0; i < n; ++i) {
        window[i % windowSize] = input[i];
        int count = std::min(windowSize, i + 1);
        output[i] = window.sum() / count;
    }
    
    return output;
}

int main() {
    std::vector<double> signal = {1.0, 2.0, 3.0, 4.0, 5.0, 6.0, 7.0, 8.0, 9.0, 10.0};
    int windowSize = 3;
    
    std::vector<double> filteredSignal = lowPassFilter(signal, windowSize);
    
    for (double value : filteredSignal) {
        std::cout << value << " ";
    }
    
    return 0;
}