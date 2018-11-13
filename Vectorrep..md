Identifier - Security class map is not in an AST?

We want to encode the AST in Vector representation. Because we already get ASTs from the Data Generation, beside that extracting tokens from ASTs seems more complex.
Do we need one vector for one program or multiple vectors, one for every AST node? 

How do we encode multiple vectors the encoding of a identifier 

```
[{'Identifier': 'Hdrw', 'Security': 'H'}, {'Identifier': 'hJzX', 'Security': 'H'}, {'Identifier': 'NWT', 'Security': 'H'}]
NWT := Null;
hJzX := Null;
Hdrw := Null;

while (-158202 == Hdrw) do {
    hJzX := (612125 + NWT)
    }

{
    'Kind': 'Seq',
    'Left': {
        'Kind': 'Assign',
        'Left': {
            'Kind': 'Var',
            'Name': 'NWT'
        },
        'Right': {
            'Kind': 'Null',
            'Value': 'Null'
        }
    },
    'Right': {
        'Kind': 'Seq',
        'Left': {
            'Kind': 'Assign',
            'Left': {
                'Kind': 'Var',
                'Name': 'hJzX'
            },
            'Right': {
                'Kind': 'Null',
                'Value': 'Null'
            }
        },
        'Right': {
            'Kind': 'Seq',
            'Left': {
                'Kind': 'Assign',
                'Left': {
                    'Kind': 'Var',
                    'Name': 'Hdrw'
                },
                'Right': {
                    'Kind': 'Null',
                    'Value': 'Null'
                }
            },
            'Right': {
                'Kind': 'While',
                'Condition': {
                    'Kind': 'Equal',
                    'Left': {
                        'Kind': 'Int',
                        'Value': -158202
                    },
                    'Right': {
                        'Kind': 'Var',
                        'Name': 'Hdrw'
                    }
                },
                'Body': {
                    'Kind': 'Assign',
                    'Left': {
                        'Kind': 'Var',
                        'Name': 'hJzX'
                    },
                    'Right': {
                        'Kind': 'Add',
                        'Left': {
                            'Kind': 'Int',
                            'Value': 612125
                        },
                        'Right': {
                            'Kind': 'Var',
                            'Name': 'NWT'
                        }
                    }
                }
            }
        }
    }
}
```

```
Identifier Vector:
[{'Identifier': 'Hdrw', 'Security': 'H'}, {'Identifier': 'hJzX', 'Security': 'H'}, {'Identifier': 'NWT', 'Security': 'H'}]
 Index H Identifier H Identifier H Identifier
(0     1   100      1     101    1       102 )



```