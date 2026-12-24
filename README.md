  1. State Variables (@State)

swift
@State private var tankCapacity = ""
@State private var currentLevel = ""
@State private var status = ""
@State private var statusColor: Color = .black
@State private var percentage = ""
Use code with caution.
* @State tells SwiftUI to watch these variables for changes and automatically refresh the screen whenever their values update.
* tankCapacity and currentLevel store the user's text inputs.
* status, statusColor, and percentage hold the output text and styling shown after calculation.

2. User Interface (body)

The layout uses a NavigationView containing a vertical stack (VStack) with 20 points of spacing between elements:
* Title: Displays "Smart Water Tank Monitor" in a large, bold, blue font.
* Text Fields: Two rounded input boxes bound to $tankCapacity and $currentLevel using two-way binding ($). .keyboardType(.decimalPad) ensures only numbers and decimals appear on the mobile keyboard.
* Action Button: Tapping "Check Status" triggers the checkTankStatus() function.
* Conditional Outputs: The if !percentage.isEmpty and if !status.isEmpty blocks ensure the result labels remain hidden until a valid check is performed.
* Spacer() & .navigationBarHidden(true): Pushes all UI elements toward the top of the screen and hides the default top navigation bar.

3. Logic & Validation (checkTankStatus())

* Input Validation (guard let): Safely converts the text inputs into decimal numbers (Double) and verifies that capacity > 0 (to prevent division by zero). If the user enters letters, leaves a field blank, or enters 0 capacity, it displays "Invalid Input" in red and stops.
* Percentage Calculation: Divides level by capacity, multiplies by 100, and formats the result to two decimal places (e.g., "45.50%").
* Motor Decision Rules:
	• Below 20% (level < 0.2 * capacity): Displays 🟢 MOTOR ON in green to refill the low tank.
	• 100% or Over (level >= capacity): Displays 🔴 MOTOR OFF in red to prevent overflow.
	• Between 20% and 99%: Displays 🟡 NO ACTION in orange.

4. Canvas Preview (#Preview)

Allows you to see and interact with the UI directly inside Xcode's live preview canvas without running the full simulator.
Would you like to:
Add edge-case validation (such as preventing negative numbers or levels higher than capacity)?Connect this UI to real sensor data (like Firebase or an IoT API)?Break this down into a viva/project report explanation?
import SwiftUI

struct ContentView: View {
    
    @State private var tankCapacity = ""
    @State private var currentLevel = ""
    @State private var status = ""
    @State private var statusColor: Color = .black
    @State private var percentage = ""
    
    var body: some View {
        NavigationView {
            VStack(spacing: 20) {
                
                Text("Smart Water Tank Monitor")
                    .font(.largeTitle)
                    .fontWeight(.bold)
                    .foregroundColor(.blue)
                
                TextField("Tank Capacity (L)", text: $tankCapacity)
                    .keyboardType(.decimalPad)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding(.horizontal)
                
                TextField("Current Water Level (L)", text: $currentLevel)
                    .keyboardType(.decimalPad)
                    .textFieldStyle(RoundedBorderTextFieldStyle())
                    .padding(.horizontal)
                
                Button("Check Status") {
                    checkTankStatus()
                }
                .frame(width: 200, height: 50)
                .background(Color.blue)
                .foregroundColor(.white)
                .cornerRadius(10)
                
                if !percentage.isEmpty {
                    Text("Water Level: \(percentage)")
                        .font(.headline)
                        .foregroundColor(.green)
                }
                
                if !status.isEmpty {
                    Text(status)
                        .font(.title2)
                        .fontWeight(.bold)
                        .foregroundColor(statusColor)
                }
                
                Spacer()
            }
            .padding()
            .navigationBarHidden(true)
        }
    }
    
    func checkTankStatus() {
        
        guard let capacity = Double(tankCapacity),
              let level = Double(currentLevel),
              capacity > 0 else {
            
            status = "Invalid Input"
            statusColor = .red
            percentage = ""
            return
        }
        
        let waterPercentage = (level / capacity) * 100
        percentage = String(format: "%.2f%%", waterPercentage)
        
        if level < (0.2 * capacity) {
            status = "🟢 MOTOR ON"
            statusColor = .green
        }
        else if level >= capacity {
            status = "🔴 MOTOR OFF"
            statusColor = .red
        }
        else {
            status = "🟡 NO ACTION"
            statusColor = .orange
        }
    }
}

#Preview {
    ContentView()
}

