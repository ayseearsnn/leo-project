# leo-project
leo_orch/
├── README.md
├── .gitignore
├── requirements.txt
├── data/
│   └── orbital_telemetry.csv
├── src/
│   ├── baseline_sim.py
│   ├── generate_telemetry.py
│   ├── predict_telemetry.py
│   ├── scheduler_sim.py
│   ├── telemetry_features.py
│   └── train_predict.py
├── tests/
│   ├── test_baseline_sim.py
│   ├── test_scheduler_sim.py
│   └── test_telemetry_model.py
├── outputs/
│   ├── baseline_sim_log.csv
│   ├── baseline_summary.json
│   ├── comparison_summary.json
│   ├── scheduled_sim_log.csv
│   ├── metrics.json
│   ├── next_minute_predictions.csv
│   ├── test_predictions.csv
│   ├── baseline_battery_temp.png
│   ├── baseline_workload.png
│   ├── comparison_battery_temp.png
│   └── comparison_workload.png
└── docs/
    ├── leo_orch_akademik_makale_tr.pdf
    ├── leo_orch_akademik_makale_en.pdf
    └── leo_orch_sunum.pptx # veya dışa aktardığın sunum dosyası
        
