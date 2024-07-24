# Introduction
After the completion of [#10](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/10), specifically in [#22](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/22), the `TestAllGraphs` functionality was restored. [#49](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/49) entailed further refinement and expansion, including the automation of various workflows. The `TestSupport` directory contains the `planaritytesting` Python package, which is comprised of modules that provide this automation support.

# Orchestrating `.g6` file generation

[#61](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/61) was satisfied by [#63](https://github.com/graph-algorithms/edge-addition-planarity-suite/pull/63), which introduced the first iteration of the `graph_generation_orchestrator.py` script. This script uses the [`multiprocessing`](https://docs.python.org/3/library/multiprocessing.html) and [`subprocess`](https://docs.python.org/3/library/subprocess.html) modules to to create a pool of threads (specifically the number of threads is how many cores the PC on which you are running the script has) and to run a blocking process on each thread that calls the Nauty `geng` executable appropriate parameterization so that for the desired graph order, the graphs for each possible edgecount are output to separate files. This script was subsequently revised in [#74](https://github.com/graph-algorithms/edge-addition-planarity-suite/pull/74).

## Preconditions

* Download and install [`Nauty`](https://pallini.di.uniroma1.it/#howtogetit) so that you have a correctly configured instance of the `geng` executable

## Usage

<details>
<summary>graph_generation_orchestrator.py help message</summary>

```
% python3 graph_generation_orchestrator.py -h
usage: python graph_generation_orchestrator.py [options]

Graph Generation Orchestrator
Orchestrates calls to nauty's geng to generate graphs for a given order, separated out into files for each edge count. The output files will have paths:
	{output_dir}/{order}/n{order}.m{num_edges}(.canonical)?.g6

options:
  -h, --help            show this help message and exit
  -g PATH_TO_GENG_EXECUTABLE, --gengpath PATH_TO_GENG_EXECUTABLE
  -l, --canonicalfiles  Generate canonical .g6 files
  -n N, --order N
  -o G6_OUTPUT_DIR, --outputdir G6_OUTPUT_DIR
                        If no output directory provided, defaults to
                        	TestSupport/results/graph_generation_orchestrator/{order}
```

</details>

<details>
<summary>Example runs of graph_generation_orchestrator.py</summary>

```
wbkboyer@Wandas-MBP planaritytesting % pwd
/Users/wbkboyer/git/edge-addition-planarity-suite-fork/TestSupport/planaritytesting
wbkboyer@Wandas-MBP planaritytesting % python3 graph_generation_orchestrator.py -g ../../../nauty/geng -n 5 -o ~/graphs
wbkboyer@Wandas-MBP planaritytesting % ls ~/graphs/5
n5.m0.g6	n5.m2.g6	n5.m5.g6	n5.m8.g6
n5.m1.g6	n5.m3.g6	n5.m6.g6	n5.m9.g6
n5.m10.g6	n5.m4.g6	n5.m7.g6

...

wbkboyer@Wandas-MBP planaritytesting % python3 graph_generation_orchestrator.py -g ../../../nauty/geng -n 5           
wbkboyer@Wandas-MBP planaritytesting % ls ../results/graph_generation_orchestrator/5
n5.m0.g6	n5.m2.g6	n5.m5.g6	n5.m8.g6
n5.m1.g6	n5.m3.g6	n5.m6.g6	n5.m9.g6
n5.m10.g6	n5.m4.g6	n5.m7.g6

```

</details>

# Orchestrating calls to `planarity` Test All Graphs functionality

[#62](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/62) was also introduced in [#63](https://github.com/graph-algorithms/edge-addition-planarity-suite/pull/63) and subsequently revised in [#74](https://github.com/graph-algorithms/edge-addition-planarity-suite/pull/74). The `planarity_testAllGraphs_orchestrator.py` follows the same pattern as `graph_generation_orchestrator.py` in leveraging the `multiprocessing` and `subprocess` Python modules to call an executable, in this case to call the `planarity` executable with parameterization 

## Prerequisites

1. The compiled `planarity` executable
2. The results of having run the `graph_generation_orchestrator.py` for the graph orders for which you wish to run all supported graph algorithms

## Usage

<details>
<summary>graph_generation_orchestrator.py help message</summary>

```
% python3 planarity_testAllGraphs_orchestrator.py -h
usage: python planarity_testAllGraphs_orchestrator.py [options]

Planarity testAllGraphs execution orchestrator

Orchestrates calls to planarity's Test All Graphs functionality.
Expects input directory to contain a subdirectory whose name is the order containing .g6 files to be tested. Each .g6 file contains all graphs of the given order with a specific number of edges:
	{input_dir}/{order}/n{order}.m{num_edges}(.makeg)?(.canonical)?.g6

Output files will have paths:
	{output_dir}/{order}/{command}/n{order}.m{num_edges}(.makeg)?(.canonical)?.{command}.out.txt

options:
  -h, --help            show this help message and exit
  -p PATH_TO_PLANARITY_EXECUTABLE, --planaritypath PATH_TO_PLANARITY_EXECUTABLE
  -l, --canonicalfiles  Indicates .g6 input files are in canonical form
  -m, --makegfiles      Indicates .g6 input files were generated by makeg
  -n N, --order N
  -i DIR_CONTAINING_G6_FILES, --inputdir DIR_CONTAINING_G6_FILES
                        If no input directory provided, defaults to
                        	TestSupport/results/graph_generation_orchestrator/{order}
  -o DIR_FOR_RESULTS, --outputdir DIR_FOR_RESULTS
                        If no output directory provided, defaults to
                        	TestSupport/results/planarity_testAllGraphs_orchestrator/{order}
```

</details>

<details>
<summary>Example runs of planarity_testAllGraphs_orchestrator.py</summary>

```
% python3 planarity_testAllGraphs_orchestrator.py -p ../../Release/planarity -n 5
% ls ../results/planarity_testAllGraphs_orchestrator/5
2	3	4	d	o	p
% ls ../results/planarity_testAllGraphs_orchestrator/5/2
n5.m0.2.out.txt		n5.m3.2.out.txt		n5.m7.2.out.txt
n5.m1.2.out.txt		n5.m4.2.out.txt		n5.m8.2.out.txt
n5.m10.2.out.txt	n5.m5.2.out.txt		n5.m9.2.out.txt
n5.m2.2.out.txt		n5.m6.2.out.txt
% cat ../results/planarity_testAllGraphs_orchestrator/5/2/n5.m7.2.out.txt
FILENAME="n5.m7.g6" DURATION="0.000"
-2 4 2 2 SUCCESS
```

</details>

# Test Table Generation

[#65](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/65) introduced the `TestTableGenerator`, which compiles the `planarity` Test All Graphs results for a given graph order and algorithm command specifier.

__MORE INFO COMING SOON__

# Running Memory Checks

## Introduction

To ensure higher code quality, we added an epic to [#59](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/59). The intent was to perform memory leak and overrun checks on all functions available from the command line. This currently includes:
* `RandomGraphs` - `planarity -r [-q] C K N`
* `RandomMaxPlanarGraphGenerator` - `planarity -rm [-q] N O [O2]`
* `SpecificGraph` - `planarity -s [-q] C I O [O2]`
* `RandomNonplanarGraphGenerator` - `planarity -rn [-q] N O [O2]`
* `TransformGraph` - `planarity -t [-q] -t(gam) I O`
* `TestAllGraphs` - `planarity -t [-q] C I O`

Where:
* `N` corresponds to the desired graph order,
* `K` corresponds to the number of graphs to generate
* `I` corresponds to the graph input file
  * _**N.B.**_ `TestAllGraphs` only supports `.g6` infiles, where `SpecificGraph` and `TransformGraph` may accept other graph input formats
* `O` and `O2` corresponds to the output file(s) to which the results of the command shall be written
* `C` corresponds to one of:
  * Planar embedding and Kuratowski subgraph isolation (`-p`)
  * Planar graph drawing by visibility representation (`-d`)
  * Outerplanar embedding and obstruction isolation (`-o`)
  * Search for subgraph homeomorphic to `K_{2,3}` (`-2`)
  * Search for subgraph homeomorphic to `K_{3,3}` (`-3`)
  * Search for subgraph homeomorphic to `K_4` (`-4`)

## Automating memory checking on MacOS using `leaks`

The `planarity_leaks_orchestrator.py` in the `TestSupport/planaritytesting/leaksorchestrator` subpackage automates using the [`leaks`](https://developer.apple.com/library/archive/documentation/Performance/Conceptual/ManagingMemory/Articles/FindingLeaks.html) utility available on MacOS to check the above `planarity` endpoints for memory issues.

### Preconditions

You must have:
* Python 3.12 installed,
* Be running on MacOS 14.5+
* Have Xcode command line tools installed, including `clang`
* Have access to the `leaks` and `script` commands
* Have compiled the `edge-addition-planarity-suite` with `-g` compiler flag and preferably without `-O<optimization level>` (see [this comment](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/59#issuecomment-2190017861) for why)
  * _**N.B.**_ If you choose `-p Debug/planarity`, you'll have to comment out [lines 76-79](https://github.com/graph-algorithms/edge-addition-planarity-suite/blob/master/c/planarityCommandLine.c#L76) in `commandLine()` of `c/planarityCommandLine.c` and recompile, otherwise the processes will hang waiting for the user to enter a character to end the debug session. This was added to keep the terminal window open when debugging in VSCode (see [this commit](https://github.com/graph-algorithms/edge-addition-planarity-suite/commit/8183f9bec5d72dee560c97e401002e95184c3ba3#diff-0c4333a2998c9e3bfd8461ddd0935c68da058b9b143e6fcb6bfaad740e0d9f0f))

### How to run the `PlanarityLeaksOrchestrator`

One must ensure that no memory issues have been introduced after modifying any of the existing endpoints listed in the introduction, one must run the jobs affected by one's changes before submitting a PR.

1. Run
    ```
    git update-index --assume-unchanged TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config.ini
    ```
    (See [`git update-index --assume-unchanged`](https://git-scm.com/docs/git-update-index#Documentation/git-update-index.txt---no-assume-unchanged) and [`git update-index` - Using "Assume Unchanged" Bit](https://git-scm.com/docs/git-update-index#_using_assume_unchanged_bit) for justification)
2.  Modify the default config in `TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config.ini` so that:
    * The jobs you wish to run have `enabled` set to `True` (the jobs unaffected by your modifications may have `enabled` set to `False`),
    * For `RandomGraphs`, `SpecificGraph`, and `TestAllGraphs` jobs, you specify the `commands_to_run` as a comma-separated list, some subset of `p, d, o, 2, 3, 4`
      * Leaving `commands_to_run` empty means you default to running *all* the various algorithm command specifiers 
    * For `SpecificGraph`, `TransformGraph`, and `TestAllGraphs` jobs, specify an `infile_path` corresponding to a `.g6` graph input file
    * For `TransformGraph` job, you specify the `output_formats_to_test` as a comma-separated list, some subset of `g, a, m`
      * Leaving `output_formats_to_test` empty means you default to transforming your input graph to each of the possible output formats
3. Run the `planarity_leaks_orchestrator.py` as a script; for example, running from within `cwd = TestSupport/planaritytesting/leaksorchestrator/`: 
    ```
    python3 planarity_leaks_orchestrator.py -p ../../../Debug/planarity >/dev/null 2>&1
    ```
    This will run all `enabled` jobs on the `planarity` executable specified after `-p` (if you exclude `-p`, defaults to `Release/planarity`, which assumes you have compiled the `planarity` executable from your VSCode development environment (see [#16 - Adding VSCode support to enable debugging](https://github.com/graph-algorithms/edge-addition-planarity-suite/pull/16) and [#54 - Create release and debug builds on supported platforms and gather timing info](https://github.com/graph-algorithms/edge-addition-planarity-suite/issues/54))

    _**N.B.**_ It is recommended to "throw away" console output by piping to `>/dev/null 2>&1` so that you don't clutter your terminal; the `leaks` logs are still output to subdirectories of the `output_dir`

<details>
<summary>-h output for planarity_leaks_orchestrator.py</summary>

```
% python3 planarity_leaks_orchestrator.py -h
usage: python planarity_leaks_orchestrator.py [options]

Planarity leaks analysis
Automates runs of leaks on MacOS to identify memory issues for the following:
- Random graphs with one small graph,
- Random max planar graph generator,
- Random nonplanar graph generator,
- Specific Graph (will only run on first graph in input file)
- Graph Transformation tool
- Test All Graphs

	N.B. One must run the planarity_leaks_config_manager.py script, and update default configuration values. For example, you must provide an infile_name for the SpecificGraph job, and any jobs you wish to run must have 'enabled' set to True.

If an output directory is specified, a subdirectory will be created to contain the results:
	{output_dir}/{test_timestamp}/
If an output directory is not specified, defaults to:
	TestSupport/results/planarity_leaks_orchestrator/{test_timestamp}/

options:
  -h, --help            show this help message and exit
  -p PATH_TO_PLANARITY_EXECUTABLE, --planaritypath PATH_TO_PLANARITY_EXECUTABLE
                        Must be a path to a planarity executable that was compiled with -g; defaults to:
                        	{planarity_project_root}/Release/planarity
  -c PATH_TO_CONFIG_FILE, --configfile PATH_TO_CONFIG_FILE
                        Optional path to planarity leaks orchestrator config file;defaults to:
                        	{planarity_project_root}/TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config.ini
  -o DIR_FOR_RESULTS, --outputdir DIR_FOR_RESULTS
                        If no output directory provided, defaults to
                        	{planarity_project_root}/TestSupport/results/planarity_leaks_orchestrator/
```
</details>

## Adding memory checks for new `planarity` endpoints

When one adds a new graph algorithm endpoint to `planarity`, it is necessary to make the following changes to `TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config_manager.py` and `TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_orchestrator.py` to perform memory checks on the new endpoint, _**which must accompany the other changes in your PR**_.

### Updating `planarity_leaks_config_manager.py`

The `planarity_leaks_config_manager.py` script is used to generate `planarity_leaks_config.ini`, which is consumed by the `planarity_leaks_orchestrator.py` to indicate the parameters for your new job.

1. In `planarity_leaks_config_manager.py`, add a new function:
    ```
    def initialize_test_<FUNCTION TO TEST>(config_path: Path) -> None:
        <FUNCTION TO TEST>_config = configparser.ConfigParser()
        <FUNCTION TO TEST>_config.read(config_path)

        <FUNCTION TO TEST>_config["<JOB NAME>"] = {
            "enabled": "False",
            "perform_full_analysis": "True",
            <OTHER REQUIRED PARAMETERS>
        }

        with open(config_path, "w", encoding="utf-8") as config_file:
            <FUNCTION TO TEST>_config.write(config_file)
    ```
    Where `<OTHER REQUIRED PARAMETERS>` are key-value pairs corresponding to parameters required for your new job in `planarity_leaks_orchestrator.py`. For example, `test_random_graphs` requires `num_graphs`, `order`, and `commands_to_run`.
    * _**N.B.**_ It is recommended that you leave lists empty and default to running jobs for all possible values; e.g. leaving `commands_to_run` empty means one wants to run a given `planarity` endpoint with all algorithm command specifiers `p, d, o, 2, 3, 4` by default. 
2. Invoke your new function within `def initialize_planarity_leaks_orchestrator_config(config_path: Path) -> None` so that when one runs the script from the command line, configuration for your new job will be written to `planarity_leaks_config.ini`

### Updating the repository's base `planarity_leaks_config.ini` to include the defaults for your new job

After updating `planarity_leaks_config_manager.py` to include the specification for the config for the new endpoint, it is necessary to run `planarity_leaks_config_manager.py` to re-initialize `planarity_leaks_config.ini` so that it will contain the config section corresponding to the new job; assuming that you are working on a feature branch of a fork of the `edge-addition-planarity-suite` repository and are in the final stages of submitting a PR:

1. Save a copy of the old `.ini` file to preserve job parameters that you can manually add back to the config file after updating the default `.ini` file and stash it
2. Run
    ```
    git update-index --no-assume-unchanged TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config.ini
    ```
3. Run the `planarity_leaks_config_manager.py` to create the new default `planarity_leaks_config.ini`
4. Stage the `planarity_leaks_config.ini` and commit with a message indicating defaults were updated in the `.ini` file
5. Run
    ```
    git update-index --assume-unchanged TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config.ini
    ```
6. Pop the stash containing the backup of the old `planarity_leaks_config.ini` and manually copy job parameters (e.g. `infile_path`) from the backup into the refreshed `planarity_leaks_config.ini` before deleting the backup.

### Adding function to `PlanarityLeaksOrchestrator` class in `planarity_leaks_orchestrator.py`

When `planarity_leaks_orchestrator.py` is run as a script from the command line, it uses the `configparser` module to read the values from the config file specified by command line parameter `-c` (defaults to `TestSupport/planaritytesting/leaksorchestrator/planarity_leaks_config.ini`). We iterate over the `configparser.ConfigParser().sections()` (one section per job), and read the expected values before invoking the corresponding function within the `PlanarityLeaksOrchestrator` class.

1. In the `PlanarityLeaksOrchestrator` class, add your new function:
    ```
    def test_<SNAKE-CASE PLANARITY ENDPOINT NAME>(self, <OTHER PARAMETERS>) -> None:
        ...
    ```
    If you wish to run the same `planarity` endpoint with multiple values (e.g. contents of list `commands_to_run`), it is recommended that you create an "internal" function `_test_<SNAKE-CASE PLANARITY ENDPOINT NAME>()` that you call using `starmap_async()` on a `multiprocessing` pool which will set up the `args` required for your `leaks` run, and calls `_run_leaks()`
2. In the body of the `if __name__ == "__main__":` conditional within the loop to iterate over each `section` in the `configparser.ConfigParser()` initialized from the contents of the file corresponding to the `config_file` `Path`, add an `elif` statement with your `<JOB NAME>`. Inside this scope, extract the values from the config using `configparser`'s builtin converters, such as `getint()` and `getboolean()`, or the custom `getlist()` converter defined in this project.

_**N.B.**_ If your config contains more exotic types, you'll need to implement your own `converter` for handling parsing the config file and add it to the `converters` `kwargs` in both `planarity_leaks_config_manager.py` and `planarity_leaks_orchestrator.py` instantiations of `configparser.ConfigParser()`; see [`configparser` - Customizing Parser Behaviour](https://docs.python.org/3/library/configparser.html#customizing-parser-behaviour) and various [StackOverflow answers](https://stackoverflow.com/a/53274707/5456879)