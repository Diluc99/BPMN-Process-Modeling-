# BPMN Process Modeling Assignment

This repository contains BPMN 2.0 process models for three business scenarios, created using **Camunda Modeler** with the core BPMN building blocks: **Start Events**, **Tasks**, **Exclusive (XOR) Gateways**, and **End Events**.

## Repository Structure

```
.
├── README.md
├── bpmn/
│   ├── employee_leave_approval.bpmn
│   ├── online_purchase_order.bpmn
│   └── it_service_request.bpmn
└── diagrams/
    ├── employee_leave_approval.png
    ├── online_purchase_order.png
    └── it_service_request.png
```

- **`bpmn/`** — the actual BPMN 2.0 model files. Open these in **Camunda Modeler** (or any BPMN 2.0–compliant tool, e.g. bpmn.io) to inspect, edit, run, or validate the models.
- **`diagrams/`** — PNG exports of the same models, for quick viewing directly on GitHub without opening a modeling tool.

---

## Scenario 1: Employee Leave Approval

![Scenario 1](diagrams/employee_leave_approval.png)

**Process description:**
An employee applies for leave through the company's HR system. The system first checks whether the employee has enough leave balance before routing the request to a manager for a decision.

**Walkthrough:**
1. **Start Event** — the employee submits a leave request.
2. **Task** — the HR system checks the leave balance.
3. **Exclusive Gateway ("Sufficient balance?")**:
   - **No** → **Task**: send an insufficient-balance notification → **End Event**.
   - **Yes** → **Task**: send the request to the manager for approval.
4. **Exclusive Gateway ("Manager approved?")**:
   - **Approve** → **Task**: update the employee's leave balance → **Task**: send an approval notification → **End Event**.
   - **Reject** → **Task**: send a rejection notification → **End Event**.

**BPMN Model:** `bpmn/employee_leave_approval.bpmn`

---

## Scenario 2: Online Purchase Order Processing

![Scenario 2](diagrams/online_purchase_order.png)

**Process description:**
A customer places an online order. The system verifies stock availability and processes payment before confirming and shipping the order.

**Walkthrough:**
1. **Start Event** — the customer places an order.
2. **Task** — the system checks product availability.
3. **Exclusive Gateway ("Product available?")**:
   - **No** → **Task**: notify the customer the product is out of stock → **End Event**.
   - **Yes** → **Task**: process the payment.
4. **Exclusive Gateway ("Payment successful?")**:
   - **No** → **Task**: notify the customer of payment failure → **End Event**.
   - **Yes** → **Task**: confirm the order → **Task**: prepare the product for shipment → **Task**: ship the order → **Task**: send the shipping confirmation → **End Event**.

**BPMN Model:** `bpmn/online_purchase_order.bpmn`

---

## Scenario 3: IT Service Request

![Scenario 3](diagrams/it_service_request.png)

**Process description:**
An employee reports an IT problem. The help desk logs and triages the request by severity, a technician investigates and resolves it (or escalates externally if it cannot be fixed internally), and the employee is notified once it's closed.

**Walkthrough:**
1. **Start Event** — the employee submits an IT support request.
2. **Task** — the help desk registers the request.
3. **Task** — the help desk checks the severity of the problem.
4. **Exclusive Gateway ("Severity level?")**:
   - **Low** → **Task**: assign to a support technician.
   - **High** → **Task**: assign to a senior technician.
   - Both branches converge (merging exclusive gateway) before the next step.
5. **Task** — the technician investigates the problem.
6. **Exclusive Gateway ("Resolvable internally?")**:
   - **Yes** → **Task**: fix the problem.
   - **No** → **Task**: escalate the problem to the external service provider.
   - Both branches converge again (merging exclusive gateway).
7. **Task** — the help desk updates the request status.
8. **Task** — the employee receives a resolution notification.
9. **End Event** — the process ends.

**BPMN Model:** `bpmn/it_service_request.bpmn`

---

## BPMN Elements Used

| BPMN Element | Purpose |
|---|---|
| Start Event | Indicates the beginning of the process |
| Task | Represents an activity or action |
| Exclusive Gateway | Represents a decision with alternative paths |
| Sequence Flow | Connects BPMN elements and shows the process flow |
| End Event | Indicates the completion of a process path |

## Tool Used

**Camunda Modeler** — all BPMN diagrams are created and saved as `.bpmn` files so they can be opened, edited, and evaluated using Camunda Modeler or any BPMN 2.0–compliant tool.

## Verification

Each model was checked to confirm that:
- The process starts with a Start Event.
- All activities are represented using Tasks.
- Decision points use Exclusive Gateways with clearly labeled, mutually exclusive conditions.
- Alternative process paths are clearly represented.
- Sequence Flows correctly connect all process elements.
- Every process path reaches an End Event.
- The diagrams are readable and logically correct.
- The `.bpmn` files open correctly in Camunda Modeler.
