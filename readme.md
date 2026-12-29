# yellowbox-azurite

Yellowbox service that runs [Azurite](https://learn.microsoft.com/en-us/azure/storage/common/storage-use-azurite), Microsoft's Azure Storage emulator, in Docker for black-box tests. Derived from [Yellowbox](https://github.com/biocatchltd/yellowbox) (`yellowbox.extras.azure_storage`).

## Installation

```bash
pip install yellowbox-azurite
```

Python 3.14 or later is required. Docker is required to run the service. The service only runs blob storage, and no Azure client is installed with it, so install one yourself, such as `azure-storage-blob`.

## Usage

```python
from azure.storage.blob import BlobServiceClient
from yellowbox.clients import docker_client

from yellowbox_azurite import AzuriteService


def test_black_box():
    with docker_client() as client, AzuriteService.run(client) as azurite:
        with BlobServiceClient.from_connection_string(azurite.connection_string) as blob_client:
            container = blob_client.create_container("my-container")
            container.upload_blob("file_1", b"data")
            assert container.download_blob("file_1").readall() == b"data"
```

Use `connection_string` to connect from the host, `container_connection_string` from a container on the same network, and `host_connection_string` from a container through the Docker host.

The service uses Azurite's default account, whose name and key are published by Microsoft and are not secret.

## License

MIT. See [LICENSE](LICENSE).
