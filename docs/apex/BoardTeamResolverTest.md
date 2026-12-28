<!-- This file is auto-generated. if you do not want it to be overwritten, set TRUE in the line below -->
<!-- DO_NOT_OVERWRITE_DOC=FALSE -->

# BoardTeamResolverTest Class

`ISTEST`

Engine-unit tests of the Team role resolver over an in-memory role hierarchy (role Id -&gt; parent role Id). 
 
Hierarchy used below: 
ceo 
├── salesVp 
│   ├── managerEast ── repEast ── juniorEast 
│   └── managerWest ── repWest 
└── serviceVp ── agent

## Class Diagram

```mermaid
graph TD
  BoardTeamResolverTest["BoardTeamResolverTest"]:::mainApexClass
  click BoardTeamResolverTest "../BoardTeamResolverTest/"
  BoardTeamResolver["BoardTeamResolver"]:::apexClass
  click BoardTeamResolver "../BoardTeamResolver/"

  BoardTeamResolverTest --> BoardTeamResolver



classDef apexClass fill:#FFF4C2,stroke:#CCAA00,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef apexTestClass fill:#F5F5F5,stroke:#999999,stroke-width:3px,rx:12px,ry:12px,shadow:drop,color:#333;
classDef mainApexClass fill:#FFB3B3,stroke:#A94442,stroke-width:4px,rx:14px,ry:14px,shadow:drop,color:#333,font-weight:bold;

linkStyle 0 stroke:#4C9F70,stroke-width:4px;
```

<!-- Apex description -->

## Apex Code

```java
/**
 * Engine-unit tests of the Team role resolver over an in-memory role hierarchy (role Id -> parent role Id).
 *
 * Hierarchy used below:
 *   ceo
 *   ├── salesVp
 *   │   ├── managerEast ── repEast ── juniorEast
 *   │   └── managerWest ── repWest
 *   └── serviceVp ── agent
 */
@IsTest
private class BoardTeamResolverTest {
    private static final Id CEO = roleId(1);
    private static final Id SALES_VP = roleId(2);
    private static final Id MANAGER_EAST = roleId(3);
    private static final Id REP_EAST = roleId(4);
    private static final Id JUNIOR_EAST = roleId(5);
    private static final Id MANAGER_WEST = roleId(6);
    private static final Id REP_WEST = roleId(7);
    private static final Id SERVICE_VP = roleId(8);
    private static final Id AGENT = roleId(9);

    private static Map<Id, Id> hierarchy() {
        return new Map<Id, Id>{
            CEO => null,
            SALES_VP => CEO,
            MANAGER_EAST => SALES_VP,
            REP_EAST => MANAGER_EAST,
            JUNIOR_EAST => REP_EAST,
            MANAGER_WEST => SALES_VP,
            REP_WEST => MANAGER_WEST,
            SERVICE_VP => CEO,
            AGENT => SERVICE_VP
        };
    }

    @IsTest
    static void teamRolesAreTheWholeSubtreeStrictlyBelowTheRole() {
        Set<Id> below = BoardTeamResolver.rolesBelow(hierarchy(), new Set<Id>{ SALES_VP });

        Assert.areEqual(new Set<Id>{ MANAGER_EAST, REP_EAST, JUNIOR_EAST, MANAGER_WEST, REP_WEST }, below);
    }

    @IsTest
    static void thePickedRoleAndItsPeersAreNotBelowIt() {
        Set<Id> below = BoardTeamResolver.rolesBelow(hierarchy(), new Set<Id>{ MANAGER_EAST });

        Assert.areEqual(new Set<Id>{ REP_EAST, JUNIOR_EAST }, below);
        Assert.isFalse(below.contains(MANAGER_EAST), 'Peers holding the picked role stay out of the Team');
        Assert.isFalse(below.contains(MANAGER_WEST), 'Sibling roles stay out of the Team');
    }

    @IsTest
    static void aLeafRoleHasNoRolesBelow() {
        Assert.isTrue(BoardTeamResolver.rolesBelow(hierarchy(), new Set<Id>{ JUNIOR_EAST }).isEmpty());
    }

    @IsTest
    static void severalRolesUnionTheirTeams() {
        Set<Id> below = BoardTeamResolver.rolesBelow(hierarchy(), new Set<Id>{ MANAGER_WEST, SERVICE_VP, REP_EAST });

        Assert.areEqual(new Set<Id>{ REP_WEST, AGENT, JUNIOR_EAST }, below);
    }

    @IsTest
    static void nestedPicksDoNotDuplicateOrDropRoles() {
        Set<Id> below = BoardTeamResolver.rolesBelow(hierarchy(), new Set<Id>{ SALES_VP, MANAGER_EAST });

        Assert.areEqual(new Set<Id>{ MANAGER_EAST, REP_EAST, JUNIOR_EAST, MANAGER_WEST, REP_WEST }, below);
    }

    @IsTest
    static void deepHierarchiesResolveEveryLevel() {
        Map<Id, Id> chain = new Map<Id, Id>{ roleId(100) => null };
        Set<Id> expected = new Set<Id>();
        for (Integer level = 101; level <= 400; level++) {
            chain.put(roleId(level), roleId(level - 1));
            expected.add(roleId(level));
        }

        Assert.areEqual(expected, BoardTeamResolver.rolesBelow(chain, new Set<Id>{ roleId(100) }));
        Assert.areEqual(299, BoardTeamResolver.rolesBelow(chain, new Set<Id>{ roleId(101) }).size());
    }

    @IsTest
    static void noPickedRolesMeansNoTeamRoles() {
        Assert.isTrue(BoardTeamResolver.rolesBelow(hierarchy(), new Set<Id>()).isEmpty());
    }

    private static Id roleId(Integer sequence) {
        return Id.valueOf(
            UserRole.SObjectType.getDescribe().getKeyPrefix() + String.valueOf(sequence).leftPad(12, '0')
        );
    }
}
```

## Fields
### `CEO`

#### Signature
```apex
private static final CEO
```

#### Type
Id

---

### `SALES_VP`

#### Signature
```apex
private static final SALES_VP
```

#### Type
Id

---

### `MANAGER_EAST`

#### Signature
```apex
private static final MANAGER_EAST
```

#### Type
Id

---

### `REP_EAST`

#### Signature
```apex
private static final REP_EAST
```

#### Type
Id

---

### `JUNIOR_EAST`

#### Signature
```apex
private static final JUNIOR_EAST
```

#### Type
Id

---

### `MANAGER_WEST`

#### Signature
```apex
private static final MANAGER_WEST
```

#### Type
Id

---

### `REP_WEST`

#### Signature
```apex
private static final REP_WEST
```

#### Type
Id

---

### `SERVICE_VP`

#### Signature
```apex
private static final SERVICE_VP
```

#### Type
Id

---

### `AGENT`

#### Signature
```apex
private static final AGENT
```

#### Type
Id

## Methods
### `hierarchy()`

#### Signature
```apex
private static Map<Id,Id> hierarchy()
```

#### Return Type
**Map<Id,Id>**

---

### `teamRolesAreTheWholeSubtreeStrictlyBelowTheRole()`

`ISTEST`

#### Signature
```apex
private static void teamRolesAreTheWholeSubtreeStrictlyBelowTheRole()
```

#### Return Type
**void**

---

### `thePickedRoleAndItsPeersAreNotBelowIt()`

`ISTEST`

#### Signature
```apex
private static void thePickedRoleAndItsPeersAreNotBelowIt()
```

#### Return Type
**void**

---

### `aLeafRoleHasNoRolesBelow()`

`ISTEST`

#### Signature
```apex
private static void aLeafRoleHasNoRolesBelow()
```

#### Return Type
**void**

---

### `severalRolesUnionTheirTeams()`

`ISTEST`

#### Signature
```apex
private static void severalRolesUnionTheirTeams()
```

#### Return Type
**void**

---

### `nestedPicksDoNotDuplicateOrDropRoles()`

`ISTEST`

#### Signature
```apex
private static void nestedPicksDoNotDuplicateOrDropRoles()
```

#### Return Type
**void**

---

### `deepHierarchiesResolveEveryLevel()`

`ISTEST`

#### Signature
```apex
private static void deepHierarchiesResolveEveryLevel()
```

#### Return Type
**void**

---

### `noPickedRolesMeansNoTeamRoles()`

`ISTEST`

#### Signature
```apex
private static void noPickedRolesMeansNoTeamRoles()
```

#### Return Type
**void**

---

### `roleId(sequence)`

#### Signature
```apex
private static Id roleId(Integer sequence)
```

#### Parameters
| Name | Type | Description |
|------|------|-------------|
| sequence | Integer |  |

#### Return Type
**Id**