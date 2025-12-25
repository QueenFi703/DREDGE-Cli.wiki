Welcome to the DREDGE wiki!
func runDiagnostics() {
    // 1️⃣ Simulated Thought
    let testThought = "This is a diagnostic check of DREDGE."
    thoughts.append(testThought)
    
    // 2️⃣ Process Insight
    surfacedInsight = DredgeEngine.process(thoughts: thoughts)
    
    // 3️⃣ Save locally and sync
    SharedStore.saveSurfaced(surfacedInsight)
    
    // 4️⃣ Voice playback
    speaker.speak(surfacedInsight)
    
    // 5️⃣ Print to console
    print("——— DREDGE DIAGNOSTICS ———")
    print("Test Thought:", testThought)
    print("Surfaced Insight:", surfacedInsight)
    if let fileURL = SharedStore.surfacedFileURL() {
        print("File exists at:", fileURL)
    }
    if let iCloudURL = SharedStore.iCloudURL {
        print("iCloud path:", iCloudURL.appendingPathComponent(SharedStore.fileName))
    }
    print("———————————————")
    
    // 6️⃣ Trigger Share Sheet automatically
    showShareSheet = true
    
    // 7️⃣ Trigger Files export automatically
    showDocumentPicker = true
}