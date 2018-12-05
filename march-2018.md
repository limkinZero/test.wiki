### Almis Web Engine - **[Home](home)**
---

# **AWE Developments - March 2018**

## **AWE v3.1**

**#50836** - Installation - AWE v3.1 - OOV (Ana Belén Roda Maldonado - 08/03/2018)

Generate a new bug fixing

 (Oihane Axpe Telleriarte - 08/03/2018)

> AWE 3.1.BF388 (3.1.44)

**#50883** - Development - AWE v3.1 - AWE Services (Asier Sampietro - 13/03/2018)

Revisar historizacion de maintains

Al usar un field con query en un maintain con audit, el SQL de historización solo trata las opciones de variable o value.

 (Pablo Javier García Mora - 13/03/2018)

**#46697** - Bug - AWE v3.1 - AWE Widgets (Pablo Vidal - 16/03/2017)

Error with component suggest multiple

The first value is overwritten by the next item

 (Pablo Javier García Mora - 14/03/2018)

**#50925** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 15/03/2018)

Minification makes date comparison fail

 (Pablo Javier García Mora - 15/03/2018)

> Minification can be restablished again on all projects

**#51001** - Development - AWE v3.1 - AWE Data Engine (Pablo Javier García Mora - 21/03/2018)

Improve database connection messages

 (Pablo Javier García Mora - 21/03/2018)

**#51000** - Bug - AWE v3.1 - AWE Widgets (Pablo Javier García Mora - 21/03/2018)

Flags are not rendered well on IE in Windows 8

 (Pablo Javier García Mora - 21/03/2018)

**#51017** - Bug - AWE v3.1 - OOV (Aitor Ugarte - 23/03/2018)

Screen configuration does not work for column labels

 (Aitor Ugarte - 23/03/2018)

**#51075** - Development - AWE v3.1 - AWE Data Engine (Pablo Vidal - 27/03/2018)

Modify ldap authentication method to allow failover connections

Also, create a pool for reuse ldap connections.

 (Pablo Vidal - 27/03/2018)

> - Add property (var.ldp.con.pol.siz) to indicate the number of connections in the LDAP pool. Default value is 5.
>
```
># Ldap connection pool size
>var.ldp.con.pol.siz=5
```
>
> - Remove property var.ldp.usr.bin from configuration.
> Ex. ldap configuration with multiple server for failover
>
>```
> ################################################
> # General ldap properties
> ################################################
> # Ldap host
> var.ldp.hst=onadc1, onadc2
> # Ldap port
> var.ldp.prt=389, 389
> # Ldap Base DN bind
> var.ldp.bdn.bin=CN=aweldapbind,CN=Users,DC=almis,DC=local
> # Ldap password bind
> var.ldp.pwd.bin=ENC(bSXgq+nMQ4KUXQ0fP7DH/7yHwv2j122YIE4gH+kP8bI=)
> # Ldap Base DN of user
> var.ldp.bdn=DC=almis,DC=local
> # Ldap connection pool size
> var.ldp.con.pol.siz=5
> # Ldap connection time out
> var.ldp.con.out=5000
> # Ldap User login property name
> var.ldp.con.usr=${var.ldp.${var.env}.usr}
>```

## **AWE v3.2**

**#50752** - Development - AWE v3.2 (David Fuentes - 01/03/2018)

AWE Dynamic Screen Builder API

 (David Fuentes - 01/03/2018)

**#50750** - Bug - AWE v3.2 - AWE AngularJS engine (Pablo Vidal - 02/03/2018)

Check `update-row` action

Validate if row exist before try update style, label and value.

Error trace:

>```
> ?serverAction=full-screen-js:39746 Row 14538451 not found
> (anonymous) @ ?serverAction=full-screen-js:39746
> ?serverAction=full-screen-js:39746 TypeError: Cannot set property '_style_' of undefined
> at Component.component.addRowStyle (?serverAction=full-screen-js:179533)
> at Component.component.updateRow (?serverAction=full-screen-js:179233)
> at Object.onUpdateRow (?serverAction=full-screen-js:177944)
>```

 (Pablo Javier García Mora - 02/03/2018)

**#50791** - Installation - AWE v3.2 (Pablo Vidal - 05/03/2018)

Generate new BF in AWE

 (Oihane Axpe Telleriarte - 05/03/2018)

> AWE V3.2.BF387 (3.2.10)

**#50922** - Bug - AWE v3.2 - AWE AngularJS engine (Pablo Vidal - 15/03/2018)

The editable layer keep when it do reset action

AWE does not control well when we reset an editable grid and there was a line in edition reset the grid, but leave the layer of the edit buttons all this considering that the line has been added with an `add-row`

 (Pablo Javier García Mora - 15/03/2018)

**#50962** - Installation - AWE v3.2 (Pablo Vidal - 20/03/2018)

Generate new BF AWE V3.2

 (Oihane Axpe Telleriarte - 20/03/2018)

> AWE 3.2.BF389 (3.2.11)

**#51011** - Installation - AWE v3.2 (Pablo Vidal - 22/03/2018)

New BF of AWE 3.2

 (Oihane Axpe Telleriarte - 22/03/2018)

> AWE 3.2.BF390 (3.2.12)

**#51028** - Development - AWE v3.2 (Pablo Vidal - 23/03/2018)

Create new action `add-row-top`

Also modify `add-row-up` and `add-row-down` actions to allow pass row id as parameter

 (Pablo Javier García Mora - 23/03/2018)

> Created new actions: `add-row-top` and `copy-row-top`
> Updated `add-row`, `add-row-up`, `add-row-down`, `copy-row`, `copy-row-up`, `copy-row-down` with a new parameter: `selectedRow`

**#51055** - Installation - AWE v3.2 (Pablo Vidal - 23/03/2018)

Generate new BF in AWE 3.2

 (Oihane Axpe Telleriarte - 26/03/2018)

> AWE 3.2.BF391 (3.2.13)
