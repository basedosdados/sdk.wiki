Os testes do pacote em python da `basedosdados` foram implementados usando o módulo [pytest](https://docs.pytest.org/en/7.1.x/contents.html). Neste documento, apresentamos convenções e padrões utilizados na nossa implementação dos testes:


## Fixtures

No âmbito do pytest, as fixtures são valores que o usuário define com o decorador `@pytest.fixture` que ficam globalmente disponíveis para os outros testes definidos no módulo. Exemplo:

```python
import pytest

@pytest.fixture
def input_value():
   input = 39
   return input

def test_divisible_by_3(input_value):
   assert input_value % 3 == 0
```

Ocorre que, pelo nosso `coding standard`, evitamos sobrescrever variáveis locais com nomes globais em uso. Para manter o uso das fixtures e compatibilizar os arquivos dos módulos de testes com nosso `coding standard`, adotamos a convenção sugerida na [documentação](https://docs.pytest.org/en/stable/reference/reference.html#pytest-fixture) do pytest:

> If a fixture is used in the same module in which it is defined, the function name of the fixture will be shadowed by the function arg that requests the fixture; one way to resolve this is to name the decorated function fixture_<fixturename> and then use @pytest.fixture(name='<fixturename>').

Para o exemplo mostrado acima, temos:

```python
@pytest.fixture(name="input_value")
def fixture_input_vallue():
```


## Testes CLI [in development]

```python
'''
Tests for the CLI module.
'''

from pathlib import Path
import shutil
import os

from click.core import Context

from basedosdados.cli.cli import cli_table
from importlib_metadata import metadata
from more_itertools import bucket

import pytest
import click.testing
from basedosdados import Storage, Dataset, Table
import basedosdados as bd
from basedosdados.exceptions import BaseDosDadosException
from google.api_core.exceptions import NotFound


DATASET_ID = "pytest"
TABLE_ID = "pytest"

TABLE_FILES = ["publish.sql", "table_config.yaml"]

templates=Path(__file__).parent / "templates"
bucket_name = "basedosdados-dev"
metadata_path = Path(__file__).parent / "tmp_bases"
ctx = Context(command=cli_table.commands['create'], obj=dict(templates=templates,bucket_name=bucket_name,metadata_path=metadata_path))

def test_create_no_path_error(testdir):
    """
    Teste if error is raised when no path is provided
    """

    shutil.rmtree(testdir / DATASET_ID / TABLE_ID, ignore_errors=True)

    runner = click.testing.CliRunner()
    result = runner.invoke(cli=cli_table.get_command(ctx=ctx, cmd_name='create'),  args=f'''--if_table_exists=replace {DATASET_ID} {TABLE_ID}''')

    assert isinstance(result.exception, BaseDosDadosException)
```