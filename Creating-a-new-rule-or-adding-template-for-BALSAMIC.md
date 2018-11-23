BALSAMIC is heavily relying on Snakemake. Thus the rule templates should follow Snakemake [rule structure](https://snakemake.readthedocs.io/en/stable/snakefiles/rules.html).

### Rule name

Rule name should be descriptive. Each word separated by underscore. First word is the bioinformatic tool or script's name. The following words describe subcommand within that bioinformatic tool and then followed by workflow specific description. For example: `bwa_mem_umi`. Workflow name or description should be avoided as much as possible.

### Conda environment within rule:

If a tool requires a specific Conda environment to be activated for the shell script, it should done as following within a rule
```
params:
  conda = get_conda_env(config["conda_env_yaml"], "bwa")
shell:
  """
source activate {params.conda};
... rest of the commands.
source deactivate
  """
```
or
```
params:
  conda = "conda_env_name"
shell:
  """
source activate {params.conda};
... rest of the commands.
source deactivate
  """
```

An example of a rule can be seen as following:

```
rule samtools_sort_index:
  input:
    bam_dir + "{sample}.bam"
  output:
    bam_dir + "{sample}.sorted.bam"
  params:
    conda = get_conda_env(config["conda_env_yaml"],"samtools") 
  threads: 4
  shell:
    "source activate {params.conda}; "
    "samtools sort -@ {threads} -o {output} {input}; "
    "samtools index -@ {threads} {output}; "
    "source deactivate "
```
