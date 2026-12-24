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

