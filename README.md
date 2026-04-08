# TerminalPathMapping
## TerminalPath Mapping – A lightweight PowerShell script that maps your current directory structure in real time for instant orientation and clutter-free path visualization.

**TerminalPath Mapping** – A PowerShell script that cleans up your terminal path display:
* Removes unnecessary file paths
* Shows minimal style file path
* Optional username display
* Shows current folder + current file/script path (Optional)
* Adjustable foreground & font color

## Before
``` C:\Users\Username\FoulderLocation\FoulderName> ```
## After
```FoulderName\FileName>> ```

## How to do it
1. Run PowerShell as an administrator.
2. Type ```Test-path $PROFILE```.
3. Type ```New-item -path $PROFILE -Type File -Force```.
4. Type ```notepad $PROFILE```.
5. Type 
```
function prompt {
  $folder = Split-Path -Leaf (Get-Location)
  # Get most recently modified file in current directory
  $file = Get-ChildItem -File | Sort-Object LastWriteTime -Descending | Select-Object -First 1
  if ($file) {
    $display = "$folder/$($file.Name)"
  } else {
    $display = $folder
  }
  Write-Host ""
  #Use terminal-supported colors
  Write-Host "$display >> " -NoNewLine -ForegroundColor Yellow 
}
```
6. Type ```.$PROFILE```
7. Type y for yes.
8. Type ```Set-ExecutionPolisy RemoteSigned```

## Feedback
If you have any feedback, please reach out to us at [LinkedIn](https://www.linkedin.com/in/siyamzaman/)
