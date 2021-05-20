```
[Unit]
Description=Kasumi

[Service]
WorkingDirectory=/opt/kasumi
ExecStart=/bin/dotnet ./Kasumi.dll
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```