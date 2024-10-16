flowchart TD
    A((Start))  --> B(generate nummer)
    B --> C@{ shape: hex, label: "inputted nummer" } -->
    D@{ shape: subproc, label: "validate" } -->
    E@{ shape: doc, label: "view result" } -->
    F{All correct} -->|Retry|B 
    F -->|true| G((End))
   
  
![Flowchart](https://github.com/user-attachments/assets/02f1e282-2179-4875-bff2-53f9353bebe2)
