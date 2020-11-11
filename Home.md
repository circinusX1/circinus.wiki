# Welcome to the amutrion wiki!


***

## ADC Analogue Input class

```cpp
//
// a program tat exits when the /tmp/adc1 value changes.
//

//create a dummy adc device file
system("echo 5 > /tmp/adc1");

::using(eADC);

// a custom ADC class 
class AdcEx extends ADC
{
    _value = 0;
    constructor(pin, name)
    {
        _value = 0;
        base.constructor(this, pin, name);  // constructor when derived
    }

    function calculate()
    {
        print("calculate() called\n");
        var v = base.get_value();
        _value = v*1000;         // do some scaling
        return _value;           
    }
};

var alive = true;
//
// constructrs
//
var default_adc = ADC(1,"internal");           // using built in HAL adc on pin 1
var extended_adc = AdcEx(2,"extend");          // using custom ADC on pin 2
var sys_adc = ADC("/tmp/adc1",BY_SYS,true,"extend"); // using builtin HAL with explicit file system

function main(cx)
{
//
//   methods
//
    var d1 = default_adc.get_value();         // get_value method
    var d2 = extended_adc.calculate();        // call our function in above class

    var d3 = sys_adc.call_back(watch);        // callback method. monitor for change
    sys_adc.set_name("alias");                // set alias name 
    print("d1 = " + d1 + " and d2=" + d2 + " d3 = " + d3 + "\n");
    return run(program,1000);
}

function program(c,d)
{
    return alive;
}

function watch(dev)
{
    print("analog event value = " +  dev.get_value() + "\n");
    alive=false;
    return true;
}
```

## FILE File in out class

##### constructors

```cpp
FILE(<script_instance>,   // when extended in script pass this 
     eTYPE,               // eVOID
     path,                // filename
     name)                // restfull json name
```
 
##### methods
```cpp
bool open(0|1|2);              // 0 RONLY, 1 W_ONLY,  2 RD-WR
void close();
bool call_back(@function(device));
string = gets(characters);
bool puts(string);
array[] = read(count)
int write(array[]);
// keep the buffer under 512 for maxim efficiency

```

### GPIO class

##### constructors
```cpp

```

##### methods
```cpp

```
