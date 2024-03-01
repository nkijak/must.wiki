```makefile
run:
    python file_with_dependencies.py
    
on_failure: !run
    pip install -r requirements.txt
    
main: on_failure
    echo "successfully ran"
```

```mermaid
sequenceDiagram
    participant must
    participant main
    participant on_failure
    participant run
    must->>main: user triggers main target
    main->>on_failure: dependency executed
    on_failure->>run: dependency executed
    run-->>on_failure: exit(0) 
    on_failure-->>main: skip due to !(up_to_date)
    main-->>main: echo "successfully ran"
    main-->>must: exit(0)
```