# ~Bugatti Veyron~
2.0.0 *TBD*

Reworked all of the internals. V8 itself is no longer exposed. You work with it via the instrumentations that have been exposed. 

### Notes
* Hot Reloading has a 1s threshold for detection. This is mainly because of the OS only providing that level of detail. As long as you call the tick method it will be able to reach out and reload the files related to your modules.

## Alfa Romeo
1.0.0 *#8AD5F1E*

V8 Binding in place, Raw and flexible. 

### Known Issues
* Function binding is a real POS. Needs reworking. 
* Hot reloading is not as functional as I would like.

