The identification task can be configured to use any subset of service identification filters. The filters are defined in a YAML file provided to the identifier at initialization.

YAML Structure

```
- name: Protocol Name
  subtype: service type (service | dataset | metadata)
  filters: 
    ors:
      - type: filter type (simple | complex | regex)
        object: object to execute the filter against (limited to content or url)
        value: the filter string
               # if type == simple: the string is a piece of text for a CONTAINS string filter
               # if type == complex: it is a nested group of filters (generally an AND group), see below for more info
               # if type == regex: the value is the regex for a findall filter
  service_description: 
  datasets:
  metadatas:
  errors:
  versions:
    # assumed xpath filter to pull a version value from the response
    checks:
      ors:
    # if this filter matches it uses the default value provided
    defaults:
```