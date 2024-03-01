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
    actor must
    participant main
    participant on_failure
    participant run
    must->>main: user triggers main target
    activate main
    main->>on_failure: dependency executed
    

    alt run has clean exit
activate on_failure
    on_failure->>run: dependency executed
       activate run
       run-->>on_failure: exit(0) 
       deactivate run
       deactivate on_failure
       on_failure-->>main: skip due to !(up_to_date)
    else run has failed
activate on_failure
    on_failure->>run: dependency executed
       activate run
       run-->>on_failure: exit(2)
       deactivate run
       on_failure-->on_failure: pip install
       on_failure-->>main: exit(0)
       deactivate on_failure
    end
    main-->main: echo "successfully ran"
    deactivate main
    main-->>must: exit(0)
```