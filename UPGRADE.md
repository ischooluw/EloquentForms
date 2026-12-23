# Upgrade Guide

## Upgrading to 13.1.1 from 13.0.x or 13.1.0

13.1.1 moves EloquentForms from `maatwebsite/excel` 3.1 to 4.0. Excel 4.0 brings
`phpoffice/phpspreadsheet` 5, which supports PHP 8.5. Excel 3.1 depends on
PhpSpreadsheet 1.x, which does not install on PHP 8.5.

> **This release contains breaking changes.** The move to the 13.1 line
> signals them, but a `^13.0` constraint still picks up 13.1.1 on your next
> `composer update`. Review the sections below before updating. To stay on
> 13.0.x until you are ready, require `ischooluw/eloquent-forms` as `~13.0.1`.

13.1.0 was tagged before this change was merged, so it is identical to 13.0.1:
it still uses excel 3.1 and has no breaking changes. Published versions can't
be re-pointed, so the change ships as 13.1.1.

### Who is affected

| If your application... | Impact | Section |
|---|---|---|
| has its own exports or imports built on `maatwebsite/excel` | **Likely** | [Your own exports and imports](#your-own-exports-and-imports) |
| requires `maatwebsite/excel` in its own `composer.json` | **Likely** | [Composer constraints](#composer-constraints) |
| extends `Nickwest\EloquentForms\Exports\TableExporter` | Possible | [TableExporter signatures](#tableexporter-signatures) |
| works with PhpSpreadsheet objects directly | Possible | [PhpSpreadsheet 5](#phpspreadsheet-5) |
| only uses `Excel::download($table->Exporter, ...)` | None | — |

The requirements are otherwise unchanged: PHP 8.3 or newer and Laravel 13.
PHP 8.5 is now supported.

### Composer constraints

If your application requires `maatwebsite/excel` itself, change the constraint
to `^4.0`:

```json
"maatwebsite/excel": "^4.0"
```

If you leave it at `^3.1`, Composer cannot install EloquentForms 13.1.1. It
keeps 13.0.x or 13.1.0 without an error, so you will not get this release or later ones.

### Your own exports and imports

EloquentForms requires excel 4.0, so your application gets it too. Excel 4.0
adds native types to its whole API. Any class in your application that
implements an excel concern or uses its traits must match. The full list is in
excel's
[UPGRADE-4.x.md](https://github.com/SpartnerNL/Laravel-Excel/blob/4.x/UPGRADE-4.x.md);
these are the changes most applications hit.

**Concern methods need return types.** PHP refuses to load a class whose
signature does not match the typed interface:

```php
// Before (3.1)
public function collection()
{
    return $this->rows;
}

// After (4.0)
public function collection(): Collection
{
    return $this->rows;
}
```

The same applies to imports. For example, `ToCollection::collection(Collection $rows)`
must now declare `: void`.

**Don't redeclare `Exportable` or `Importable` properties.** The traits now
declare `$fileName`, `$writerType`, `$headers`, `$filePath`, `$disk`,
`$diskOptions` and `$readerType` themselves, with native types. Declaring them
again in your class with a different type or default is a fatal error
(`... define the same property ($writerType) in the composition of ...`). Set
the value in the constructor instead:

```php
use Maatwebsite\Excel\Excel;

// Before (3.1)
class UsersExport implements FromCollection
{
    use Exportable;

    private $writerType = Excel::CSV;
    private $headers = ['Content-Type' => 'text/csv'];
}

// After (4.0)
class UsersExport implements FromCollection
{
    use Exportable;

    public function __construct()
    {
        $this->writerType = Excel::CSV;
        $this->headers = ['Content-Type' => 'text/csv'];
    }
}
```

**Stricter return types on `store()`, `queue()` and `import()`.** If you
type-hint their results, see excel's upgrade guide for the new types.

The published `config/excel.php` is unchanged. There's no need to republish it.

### TableExporter signatures

`TableExporter` now declares native return types. Subclasses that override
these methods must match:

```php
public function collection(): \Illuminate\Support\Enumerable
public static function afterSheet(\Maatwebsite\Excel\Events\AfterSheet $event): void
```

### PhpSpreadsheet 5

PhpSpreadsheet goes from 1.x to 5.x, past the breaking changes in 2.0, 3.0, 4.0
and 5.0. Code that only uses excel's own API is largely unaffected. Review any
code that works with PhpSpreadsheet directly, such as:

- `AfterSheet` and other event listeners that call
  `$event->sheet->getDelegate()`;
- `WithCharts`, `WithDrawings` and custom value binders;
- direct use of classes such as `NumberFormat`, `Style` or `Coordinate`.

See the PhpSpreadsheet
[changelog](https://github.com/PHPOffice/PhpSpreadsheet/blob/master/CHANGELOG.md).

### Checking your application

Signature and property mismatches are fatal errors, but PHP only reports them
when it loads the class, so they can hide until someone runs that export. After
updating, list the classes to review, then load every `App\` class once to
surface any errors:

```bash
# Every class that uses excel, to review against the sections above
grep -rln 'Maatwebsite\\Excel' app/

# Load every App\ class; a mismatch stops here with a fatal error
composer dump-autoload --optimize
php -r 'require "vendor/autoload.php";
    foreach (array_keys(require "vendor/composer/autoload_classmap.php") as $class) {
        if (str_starts_with($class, "App\\")) {
            class_exists($class) || interface_exists($class) || trait_exists($class);
        }
    }
    echo "All App classes loaded\n";'
```

Then run each export and import once.
