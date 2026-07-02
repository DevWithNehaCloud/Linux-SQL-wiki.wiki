---

## 💡 Technical Note: Deep-Dive into Dynamic Resource Linking (Why `outputs.tf` is Critical)

To avoid hardcoding and manual copy-pasting of OCI OCIDs, this architecture relies heavily on Terraform's **implicit dependency mapping** via outputs. Here is the exact lifecycle breakdown of how IDs flow across runtime:

### 1. The Internal Attribute Generation (`.id`)
Inside our core module (`main.tf`), we defined our resource with a local identifier: `oci_identity_compartment.my_compartment`. 
* The **`.id`** suffix is a fixed, built-in system attribute of the Oracle OCI provider. 
* The moment Oracle Cloud successfully provisions the parent compartment, it generates a unique runtime OCID. Terraform captures this value inside `oci_identity_compartment.my_compartment.id`.

### 2. The Packaging Layer (`outputs.tf`)
Because variables inside a module are encapsulated (isolated), the root execution workspace cannot see this internal `.id` natively. We expose it by creating an output block:
```hcl
output "compartment_id" {
  value = oci_identity_compartment.my_compartment.id
}

```
compartment_id acts as a custom public label/envelope holding that dynamic runtime value.

3. Consuming the Variable in Child Modules (compartment.tf)
When provisioning the sequential downstream tracks (swiggy_dev_storage and swiggy_dev_network), we reference that specific exposed envelope:



compartment_parent_id = module.swiggy_dev_parent.compartment_id


### 🧠 Architectural Summary for Future Reference

Here is the exact data flow chain during execution:

1. 🚀 OCI Cloud Infrastructure Engine
   └── Generates the real live OCID string as a built-in attribute: `.id`
   
2. 📦 Shared Module Wrapper (outputs.tf)
   └── Packs that raw ID into a clean public envelope named: `compartment_id`
   
3. 🛠️ Dev Workspace Caller (compartment.tf)
   └── Child modules catch that envelope instantly using: `module.swiggy_dev_parent.compartment_id`

Without this automated chain, deploying a multi-tier infrastructure in a single execution track is impossible because child layers cannot look into the cloud or see other modules without a public output envelope.