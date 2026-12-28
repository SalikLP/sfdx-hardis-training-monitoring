<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardFormulaContext Class

Formula measure evaluation context: one slot per Measure of a Widget, A &#x3D; Measure 1 … F &#x3D; Measure 6. 
 
 `FormulaEval` only evaluates against a deployed `global` Apex class with `global` members (a `public` class fails 
to build, verified in an org), so this class is `global` . Its shape is fixed: Measures are mapped to slots by 
position, never by name. Used only by `BoardFormula` .

## Class Diagram

```mermaid
graph TD
  BoardFormulaContext["BoardFormulaContext"]:::mainApexClass
  click BoardFormulaContext "../BoardFormulaContext/"
  BoardFormula["BoardFormula"]:::apexClass
  click BoardFormula "../BoardFormula/"

  BoardFormulaContext --> BoardFormula

  BoardFormula --> BoardFormulaContext


classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
linkStyle 1 stroke:#FF8C00,stroke-width:2px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Formula measure evaluation context: one slot per Measure of a Widget, A = Measure 1 … F = Measure 6.
 *
 * `FormulaEval` only evaluates against a deployed `global` Apex class with `global` members (a `public` class fails
 * to build, verified in an org), so this class is `global`. Its shape is fixed: Measures are mapped to slots by
 * position, never by name. Used only by `BoardFormula`.
 */
global class BoardFormulaContext {
    global Decimal A;
    global Decimal B;
    global Decimal C;
    global Decimal D;
    global Decimal E;
    global Decimal F;
}
```

## Fields
### `A`

#### Signature
```apex
global A
```

#### Type
Decimal

---

### `B`

#### Signature
```apex
global B
```

#### Type
Decimal

---

### `C`

#### Signature
```apex
global C
```

#### Type
Decimal

---

### `D`

#### Signature
```apex
global D
```

#### Type
Decimal

---

### `E`

#### Signature
```apex
global E
```

#### Type
Decimal

---

### `F`

#### Signature
```apex
global F
```

#### Type
Decimal