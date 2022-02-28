I've recently made some significant updates to this repository, so I figured I'd write a little bit about how I've developed it. Below should be key information regarding:

- Schema file
- Helper functions
- Config files
- Conda YAML files

## Schema File

I've essentially implemented the same approach as the `nf-core` pipelines by using a Schema file. The schema contains metadata information about the implicit pipeline itself, but also all the information about sub-workflows and their arguments. The idea is that the schema file gets updated once, with changes propagating throughout the workflow without manual intervention.

## Schema structure

The structure of the schema file is (currently) as follows.

```yaml
{
    version: "",
    title: "",
    description: "",
    definitions: {
        mandatory: {
            title: "",
            description: "",
            arguments: {
                arg-1: {
                    type: "<string/integer/boolean/memoryUnit/duration>",
                    format: "<directory-path/file-path>",
                    pattern: <regex>,
                    nfiles: <int>
                    description: "<text>",
                    optional: <boolean>
                }
            }
        },
        sub-workflow-1: {
            title: "",
            description: "",
            arguments: {
                arg-1: {
                    type: "<string/integer/boolean/memoryUnit/duration>",
                    format: "<directory-path/file-path>",
                    pattern: <regex>,
                    nfiles: <int>
                    description: "<text>",
                    optional: <boolean>
                },
                arg-2: {
                    type: "<string/integer/boolean/memoryUnit/duration>",
                    format: "<directory-path/file-path>",
                    pattern: <regex>,
                    nfiles: <int>
                    description: "<text>",
                    optional: <boolean>
                }
            }
        }
    }
}
```

### Top level keys

The top level keys provide the following information:

- **version**: Version of the implicit workflow
- **title**: Title of the implicit workflow
- **description**: Description of the implicit workflow
- **definitions**: Contains nested keys for mandatory arguments and the sub-workflows

### Second level keys

The second level keys which reside within `definitions` (name taken from `nf-core`) correspond to the mandatory arguments needed by the implicit workflow to run, along with all sub-workflows and the information relating to them.

You'll notice that each second-level key has the same `title` and `description` fields. They also have a new key:

- **arguments**: The argument names for the mandatory or sub-workflows.

### Argument keys

Once we're at the level of the workflows (or mandatory arguments), we are at the point where we're defining the arguments needed by the sub-workflows. The arguments are usually described with at least three main pieces of information, but can have more if required.

- **type**: What is the expected data type for the variable (e.g. 'string', 'int', 'boolean' etc...)
- **format**: This is a custom field that describes if the input is a file-path or directory-path
- **description**: A simple description of the argument (printed in the help page)
- **valid**: Typically a list of accepted inputs. A user provided argument will be checked against this list
- **pattern**: A regular expression that is used to match files in user provided paths
- **nfiles**: The number of files to match and return using `Nextflow` built-in functions
- **optional**: Boolean as to whether the argument is optional or not