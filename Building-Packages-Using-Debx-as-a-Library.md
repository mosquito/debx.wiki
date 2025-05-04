# Building Packages Using Debx as a Library

Debx is a Python library for creating, reading, and manipulating Debian package files. It provides a simple, pure-Python implementation with no external dependencies, making it easy to integrate into your projects. This wiki page will guide you through the process of building Debian packages programmatically using the Debx library.

## Installation

First, install the Debx package using pip:

```python
pip install debx
```

## Basic Package Creation

Here's a basic example of creating a Debian package with Debx:

```python
from debx import DebBuilder, Deb822

# Initialize the builder
builder = DebBuilder()

# Create control information
control = Deb822({
    "Package": "example",
    "Version": "1.0.0",
    "Architecture": "all",
    "Maintainer": "Your Name <your.email@example.com>",
    "Description": "Example package\n This is an example package created with debx.",
    "Section": "utils",
    "Priority": "optional"
})

# Add control file to the package
builder.add_control_entry("control", control.dump())

# Add executable file to the package
builder.add_data_entry(
    b"#!/bin/sh\necho 'Hello, world!'\n", 
    "/usr/bin/example", 
    mode=0o755
)

# Build the package and write to a file
with open("example.deb", "wb") as f:
    f.write(builder.pack())
```

## Building a More Complex Package

For more complex packages, you might want to add multiple files, create symlinks, and set custom file attributes:

```python
from pathlib import Path, PurePosixPath
from debx import DebBuilder, Deb822

# Initialize the builder
builder = DebBuilder()

# Create control information with multi-line description
control = Deb822({
    "Package": "myapp",
    "Version": "1.2.3",
    "Architecture": "amd64",
    "Maintainer": "Your Name <your.email@example.com>",
    "Depends": "libc6 (>= 2.14), libsomething (>= 1.0)",
    "Description": "My Application Package\n"
                   " This package contains a wonderful application\n"
                   " with multiple features.\n"
                   " .\n"
                   " Second paragraph of the description.\n",
    "Section": "utils",
    "Priority": "optional"
})

# Add control files
builder.add_control_entry("control", control.dump())

# Add a preinst script
preinst_script = "#!/bin/sh\necho 'Preparing to install...'\nexit 0\n"
builder.add_control_entry("preinst", preinst_script, mode=0o755)

# Add binary files
with open("path/to/your/binary", "rb") as f:
    binary_data = f.read()
builder.add_data_entry(
    binary_data,
    "/usr/bin/myapp",
    mode=0o755,
    uid=0,
    gid=0
)

# Add configuration files
config_data = b"""# Configuration for myapp
port = 8080
log_level = info
"""
builder.add_data_entry(
    config_data,
    "/etc/myapp/config.conf",
    mode=0o644
)

# Add a symlink
builder.add_data_entry(
    b"",  # Empty content for symlinks
    "/usr/bin/myapp-link",
    symlink_to="/usr/bin/myapp"
)

# Build the package and write to a file
with open("myapp_1.2.3_amd64.deb", "wb") as f:
    f.write(builder.pack())
```

## Adding Multiple Files from a Directory

To add all files from a directory structure:

```python
import os
from pathlib import Path, PurePosixPath
from debx import DebBuilder, Deb822

# Initialize the builder
builder = DebBuilder()

# Add control file
control = Deb822({
    "Package": "myapp",
    "Version": "1.0.0",
    "Architecture": "all",
    "Maintainer": "Your Name <your.email@example.com>",
    "Description": "My application package",
    "Section": "utils",
    "Priority": "optional"
})
builder.add_control_entry("control", control.dump())

# Add files from a directory structure
source_dir = Path("path/to/source")
base_destination = PurePosixPath("/usr/share/myapp")

for root, dirs, files in os.walk(source_dir):
    root_path = Path(root)
    for file in files:
        file_path = root_path / file
        # Calculate relative path from source_dir
        rel_path = file_path.relative_to(source_dir)
        # Construct destination path
        dest_path = base_destination / rel_path
        
        # Read file content
        with open(file_path, "rb") as f:
            content = f.read()
        
        # Set appropriate mode based on file type
        mode = 0o755 if os.access(file_path, os.X_OK) else 0o644
        
        # Add file to the package
        builder.add_data_entry(content, dest_path, mode=mode)

# Build the package
with open("myapp_1.0.0_all.deb", "wb") as f:
    f.write(builder.pack())
```

## Adding Package Scripts

Debian packages often include scripts for various installation phases:

```python
# Add maintainer scripts
preinst = """#!/bin/sh
# Pre-installation script
echo "Preparing for installation..."
exit 0
"""
builder.add_control_entry("preinst", preinst, mode=0o755)

postinst = """#!/bin/sh
# Post-installation script
echo "Configuring package..."
# Create required directories
mkdir -p /var/lib/myapp
# Set permissions
chown -R myapp:myapp /var/lib/myapp
exit 0
"""
builder.add_control_entry("postinst", postinst, mode=0o755)

prerm = """#!/bin/sh
# Pre-removal script
echo "Preparing for removal..."
# Stop services
service myapp stop || true
exit 0
"""
builder.add_control_entry("prerm", prerm, mode=0o755)

postrm = """#!/bin/sh
# Post-removal script
echo "Cleaning up..."
# Remove data directory on purge
if [ "$1" = "purge" ]; then
    rm -rf /var/lib/myapp
fi
exit 0
"""
builder.add_control_entry("postrm", postrm, mode=0o755)
```

## Working with Control Files

The Deb822 class makes it easy to work with Debian control files:

```python
from debx import Deb822

# Create a new control file
control = Deb822()
control["Package"] = "myapp"
control["Version"] = "1.0.0"
control["Architecture"] = "all"
control["Depends"] = "libc6, libsomething (>= 1.0)"
control["Description"] = "My application\n This is a multi-line description\n for my application."

# You can also update fields
control["Version"] = "1.0.1"

# Convert to string for storage
control_text = control.dump()

# Parse existing control file
with open("control", "r") as f:
    existing_control = Deb822.parse(f.read())
    
# Access fields
package_name = existing_control["Package"]
version = existing_control["Version"]
```

## Advanced Example: Creating a Complete Package

Here's a more complete example that includes multiple files, directories, and maintainer scripts:

```python
from pathlib import Path, PurePosixPath
from debx import DebBuilder, Deb822

def create_deb_package(
    package_name,
    version,
    architecture,
    description,
    maintainer,
    depends=None,
    source_directory=None,
    output_file=None
):
    """Create a Debian package with the specified parameters."""
    builder = DebBuilder()
    
    # Create control file
    control = Deb822({
        "Package": package_name,
        "Version": version,
        "Architecture": architecture,
        "Maintainer": maintainer,
        "Description": description,
        "Section": "utils",
        "Priority": "optional"
    })
    
    if depends:
        control["Depends"] = depends
        
    builder.add_control_entry("control", control.dump())
    
    # Add maintainer scripts
    postinst = f"""#!/bin/sh
echo "Configuring {package_name}..."
# Create required directories
mkdir -p /var/lib/{package_name}
exit 0
"""
    builder.add_control_entry("postinst", postinst, mode=0o755)
    
    # Add files from source directory if provided
    if source_directory:
        source_dir = Path(source_directory)
        dest_base = PurePosixPath(f"/usr/share/{package_name}")
        
        for file_path in source_dir.glob("**/*"):
            if file_path.is_file():
                rel_path = file_path.relative_to(source_dir)
                dest_path = dest_base / rel_path
                
                # Read file content
                with open(file_path, "rb") as f:
                    content = f.read()
                
                # Set mode based on file type
                mode = 0o755 if file_path.suffix in (".sh", "") and file_path.stat().st_mode & 0o100 else 0o644
                
                # Add file to package
                builder.add_data_entry(content, dest_path, mode=mode)
    
    # Add a simple executable
    hello_script = f"""#!/bin/sh
echo "Hello from {package_name} version {version}!"
"""
    builder.add_data_entry(
        hello_script.encode("utf-8"),
        f"/usr/bin/{package_name}",
        mode=0o755
    )
    
    # Build the package
    package_data = builder.pack()
    
    # Save to file if output_file is provided
    if output_file:
        with open(output_file, "wb") as f:
            f.write(package_data)
            
    return package_data

# Example usage
create_deb_package(
    package_name="myapp",
    version="1.0.0",
    architecture="all",
    description="My application package\n This is a sample application.",
    maintainer="Your Name <your.email@example.com>",
    depends="libc6 (>= 2.14)",
    source_directory="./app_files",
    output_file="myapp_1.0.0_all.deb"
)
```

## Best Practices

When building Debian packages with Debx, follow these best practices:

1. Always include comprehensive metadata in the control file (Package, Version, Architecture, Maintainer, Description, etc.)
2. Set appropriate file permissions (executable files should have mode 0o755)
3. Include maintainer scripts when necessary (preinst, postinst, prerm, postrm)
4. Use absolute paths (starting with "/") for all files in the package
5. Handle cleanup in postrm scripts to avoid leaving files after package removal
6. Properly manage dependencies in the control file
7. Calculate and include MD5 checksums (handled automatically by Debx)
8. Follow Debian packaging conventions for file placement
   - Executables: /usr/bin/
   - Configuration files: /etc/
   - Data files: /usr/share/package-name/
   - Libraries: /usr/lib/
   - Documentation: /usr/share/doc/package-name/

## Conclusion

Debx provides a simple, pure-Python way to create Debian packages programmatically. By using the DebBuilder and Deb822 classes, you can easily create, manipulate, and build Debian packages without requiring external tools.

For more complex packaging needs, consider using the command-line interface provided by Debx or explore more advanced Debian packaging tools like dpkg-deb or debhelper.