Note that there is an attached M2 file from this session.  

*All the variables are defined function level.  So if you do := in a function for local assignment and then use that letter again in a function you need to use = since the previous := has already set it to be local.  This includes for loops and if/then statements.  

*Note that local only takes one argument.  So you can't do local(a,b), but can do local a to create an instance of a local variable a that has a null value as default.  

*Preferred is to not make a ring variable a local variable as the user needs access.  Also, in packages, refer to ring variables using things like R_i as you also don't want to assume the ring variable names are something particular as the user has their choice there also.  

