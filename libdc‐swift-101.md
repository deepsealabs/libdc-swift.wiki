### 1.1 What is a descriptor?
Typically a descriptor is defined this way (according to libdivecomputer):
```
typedef struct dc_descriptor_t {
    const char *vendor;
    const char *product;
    dc_family_t type;
    unsigned int model;
    unsigned int transports;
} dc_descriptor_t;
```
