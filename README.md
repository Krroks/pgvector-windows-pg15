# pgvector for Windows — PostgreSQL 15 x86_64

Pre-compiled [pgvector](https://github.com/pgvector/pgvector) extension for **PostgreSQL 15** on **Windows x86_64**.

## Version

- pgvector: 0.8.5
- PostgreSQL: 15
- Platform: Windows x86_64
- Compiler: MSVC (Visual Studio 2022 Build Tools)

## Installation

Copy the files to your PostgreSQL 15 installation:

| File | Destination |
|------|-------------|
| `vector.dll` | `C:\Program Files\PostgreSQL\15\lib\` |
| `vector.lib` | `C:\Program Files\PostgreSQL\15\lib\` |
| `vector.control` | `C:\Program Files\PostgreSQL\15\share\extension\` |
| `vector--0.8.5.sql` | `C:\Program Files\PostgreSQL\15\share\extension\` |

Then run in psql:

```sql
CREATE EXTENSION vector;
```
