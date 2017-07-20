# Solar systems:

Arguments:
* 'id' - list of ids of solar systems you want to get (used only for '/api/solar_system'; comma is delimiter)
* 'name' - name of solar system you want to get
* 'region' - region id of solar system

***
**GET** /api/solar_system 
> return list of all exists solar systems in database (arguments is filters of solar systems; argument 'name' can be list as 'id')

**GET** /api/solar_system/<int:solar_system_id>
> return information about <solar_system_id> (arguments is filters)

**POST** /api/solar_system/<int:solar_system_id>
> create new solar system with id=<solar_system_id> and other required information from arguments (need all of them)

# Signatures:

Arguments:
* 'code' - list of signatures codes (comma is delimiter)
* 'name' - name's id of signature (always single value)
* 'type' - type's id of signature (always single value)

***
**GET** /api/solar_system/<int:solar_system_id>/signature
> return list of all known signatures for solar system with id=<solar_system_id> (arguments is filters)

**POST** /api/solar_system/<int:solar_system_id>/signature
> create new signatures in solar system with id=<solar_system_id> (Arguments is addition information. Always require codes. If codes list has more then one signature, all signatures will create with same type and name)

**PUT** /api/solar_system/<int:solar_system_id>/signature
> update signature in solar system with id=<solar_system_id>(Arguments is addition information. Always require codes. Can update only one signature per request)

# How to use arguments
Use it by writing '?' after API link and then '<argument>=<value>', use ampersant ('&') to set more then one argument.

### Example
**POST** /api/solar_system/30004147/signature?name=5&type=2
> return signatures in solar system with id=30004147 and signature should be type=2 and name=5 (type and name is id in database for signature type and name)