import math

def calculate_thermal_resistance(length, k_value, area):
    """
    Calculates the Thermal Resistance (R_t) of a material.
    Formula: R_t = L / (k * A)
    
    Parameters:
    length (L): Thickness of the material in meters (m)
    k_value (k): Thermal conductivity in W/mK
    area (A): Surface area in m^2
    """
    try:
        # Standard Engineering Formula
        r_t = length / (k_value * area)
        return round(r_t, 4)
    except ZeroDivisionError:
        return "Error: Conductivity and Area must be greater than zero."

# --- Example Engineering Case (MEEN 407) ---
# Case: A brick wall, 0.15m thick, k = 0.72 W/mK, Area = 12m^2
thickness = 0.15
conductivity = 0.72
surface_area = 12.0

resistance = calculate_thermal_resistance(thickness, conductivity, surface_area)

print("-" * 30)
print("THERMAL ANALYSIS REPORT")
print("-" * 30)
print(f"Material Thickness: {thickness} m")
print(f"Conductivity (k):    {conductivity} W/mK")
print(f"Surface Area:        {surface_area} m^2")
print("-" * 30)
print(f"TOTAL RESISTANCE (R_t): {resistance} K/W")
print("-" * 30)

