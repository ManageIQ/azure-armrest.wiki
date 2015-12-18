The StorageAccountService class has a few methods beyond the common methods found in all ResourceBasedProviderService subclasses.

#### Account Keys

Getting at data within the storage account itself, such as blob or file data, requires a separate account key. Unless you are generating your own shared access signature, you will need to get a key to access the storage account.

```
sas = Azure::Armrest::StorageAccountService.new(conf)
sas.list_account_keys
```

Unlike most methods, this returns a plain, two-element hash with "key1" and "key2" as the keys with their corresponding value. In practice, you may use either key to access a storage account.

If you are concerned that your keys may have been compromised in some way, then you can regenerated your storage account keys:

`sas.regenerate_storage_account_keys`