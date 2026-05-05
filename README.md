# Plana
Plan your day
import 'package:flutter/material.dart';

void main() {
  runApp(const SmartSchedulerApp());
}

class SmartSchedulerApp extends StatelessWidget {
  const SmartSchedulerApp({super.key});

  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Smart Time Scheduler',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.indigo),
        useMaterial3: true,
      ),
      home: const SchedulerHomePage(),
    );
  }
}

class Task {
  final String id;
  final String title;
  final int estimatedMinutes;
  final int priority; // higher = more important
  final bool isLongTerm;

  Task({
    required this.id,
    required this.title,
    required this.estimatedMinutes,
    required this.priority,
    required this.isLongTerm,
  });

  Task copyWith({
    String? id,
    String? title,
    int? estimatedMinutes,
    int? priority,
    bool? isLongTerm,
  }) {
    return Task(
      id: id ?? this.id,
      title: title ?? this.title,
      estimatedMinutes: estimatedMinutes ?? this.estimatedMinutes,
      priority: priority ?? this.priority,
      isLongTerm: isLongTerm ?? this.isLongTerm,
    );
  }
}

class ScheduledBlock {
  final Task task;
  final DateTime start;
  final DateTime end;

  ScheduledBlock({
    required this.task,
    required this.start,
    required this.end,
  });
}

class SchedulerHomePage extends StatefulWidget {
  const SchedulerHomePage({super.key});

  @override
  State<SchedulerHomePage> createState() => _SchedulerHomePageState();
}

class _SchedulerHomePageState extends State<SchedulerHomePage> {
  final List<Task> _tasks = [];
  final _titleController = TextEditingController();
  final _durationController = TextEditingController();
  int _priority = 1;
  bool _isLongTerm = false;

  // For simplicity, we fix the window to today 4pm–8pm.
  TimeOfDay _startTime = const TimeOfDay(hour: 16, minute: 0);
  TimeOfDay _endTime = const TimeOfDay(hour: 20, minute: 0);

  List<ScheduledBlock> _schedule = [];

  @override
  void dispose() {
    _titleController.dispose();
    _durationController.dispose();
    super.dispose();
  }

  void _addTask() {
    final title = _titleController.text.trim();
    final duration = int.tryParse(_durationController.text.trim());

    if (title.isEmpty || duration == null || duration <= 0) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Enter a valid title and duration.')),
      );
      return;
    }

    setState(() {
      _tasks.add(
        Task(
          id: DateTime.now().microsecondsSinceEpoch.toString(),
          title: title,
          estimatedMinutes: duration,
          priority: _priority,
          isLongTerm: _isLongTerm,
        ),
      );
      _titleController.clear();
      _durationController.clear();
      _priority = 1;
      _isLongTerm = false;
    });
  }

  Future<void> _pickStartTime() async {
    final picked = await showTimePicker(
      context: context,
      initialTime: _startTime,
    );
    if (picked != null) {
      setState(() {
        _startTime = picked;
      });
    }
  }

  Future<void> _pickEndTime() async {
    final picked = await showTimePicker(
      context: context,
      initialTime: _endTime,
    );
    if (picked != null) {
      setState(() {
        _endTime = picked;
      });
    }
  }

  void _generateSchedule() {
    if (_tasks.isEmpty) {
      ScaffoldMessenger.of(context).showSnackBar(
        const SnackBar(content: Text('Add at least one task.')),
      );
      return;
    }

    final now = DateTime.now();
    final todayStart = DateTime(
      now.year,
      now.month,
      now.day,
      _startTime.hour,
      _startTime.minute,
    );
    final todayEnd = DateTime(
      now.year,
      now.month,
      now.day,
      _endTime.hour,
      _endTime.minute,
    );

    final schedule = generateSmartSchedule(
      tasks: List<Task>.from(_tasks),
      firstDayStart: todayStart,
      firstDayEnd: todayEnd,
      maxDaysAhead: 7, // plan up to a week ahead
    );

    setState(() {
      _schedule = schedule;
    });
  }

  @override
  Widget build(BuildContext context) {
    final theme = Theme.of(context);

    return Scaffold(
      appBar: AppBar(
        title: const Text('Smart Time Scheduler'),
      ),
      body: Padding(
        padding: const EdgeInsets.all(16),
        child: Column(
          children: [
            // Task input
            TextField(
              controller: _titleController,
              decoration: const InputDecoration(
                labelText: 'Task title',
              ),
            ),
            const SizedBox(height: 8),
            TextField(
              controller: _durationController,
              keyboardType: TextInputType.number,
              decoration: const InputDecoration(
                labelText: 'Estimated duration (minutes)',
              ),
            ),
            const SizedBox(height: 8),
            Row(
              children: [
                const Text('Priority:'),
                const SizedBox(width: 8),
                DropdownButton<int>(
                  value: _priority,
                  items: const [
                    DropdownMenuItem(value: 1, child: Text('1 (Low)')),
                    DropdownMenuItem(value: 2, child: Text('2')),
                    DropdownMenuItem(value: 3, child: Text('3')),
                    DropdownMenuItem(value: 4, child: Text('4')),
                    DropdownMenuItem(value: 5, child: Text('5 (High)')),
                  ],
                  onChanged: (v) {
                    if (v != null) {
                      setState(() {
                        _priority = v;
                      });
                    }
                  },
                ),
                const Spacer(),
                Row(
                  children: [
                    const Text('Long-term'),
                    Switch(
                      value: _isLongTerm,
                      onChanged: (v) {
                        setState(() {
                          _isLongTerm = v;
                        });
                      },
                    ),
                  ],
                ),
              ],
            ),
            const SizedBox(height: 8),
            Align(
              alignment: Alignment.centerRight,
              child: ElevatedButton(
                onPressed: _addTask,
                child: const Text('Add task'),
              ),
            ),
            const Divider(height: 24),

            // Time window
            Row(
              children: [
                TextButton(
                  onPressed: _pickStartTime,
                  child: Text('Start: ${_startTime.format(context)}'),
                ),
                const SizedBox(width: 8),
                TextButton(
                  onPressed: _pickEndTime,
                  child: Text('End: ${_endTime.format(context)}'),
                ),
                const Spacer(),
                ElevatedButton(
                  onPressed: _generateSchedule,
                  child: const Text('Generate schedule'),
                ),
              ],
            ),
            const SizedBox(height: 8),

            // Task list
            Expanded(
              child: Row(
                children: [
                  // Left: tasks
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text('Tasks',
                            style: theme.textTheme.titleMedium),
                        const SizedBox(height: 4),
                        Expanded(
                          child: ListView.builder(
                            itemCount: _tasks.length,
                            itemBuilder: (context, index) {
                              final t = _tasks[index];
                              return ListTile(
                                dense: true,
                                title: Text(t.title),
                                subtitle: Text(
                                  '${t.estimatedMinutes} min • Priority ${t.priority} • ${t.isLongTerm ? "Long-term" : "Single-day"}',
                                ),
                                trailing: IconButton(
                                  icon: const Icon(Icons.delete_outline),
                                  onPressed: () {
                                    setState(() {
                                      _tasks.removeAt(index);
                                    });
                                  },
                                ),
                              );
                            },
                          ),
                        ),
                      ],
                    ),
                  ),
                  const VerticalDivider(width: 16),
                  // Right: schedule
                  Expanded(
                    child: Column(
                      crossAxisAlignment: CrossAxisAlignment.start,
                      children: [
                        Text('Schedule',
                            style: theme.textTheme.titleMedium),
                        const SizedBox(height: 4),
                        Expanded(
                          child: _schedule.isEmpty
                              ? const Center(
                                  child: Text(
                                    'No schedule yet.\nAdd tasks and tap "Generate schedule".',
                                    textAlign: TextAlign.center,
                                  ),
                                )
                              : ListView.builder(
                                  itemCount: _schedule.length,
                                  itemBuilder: (context, index) {
                                    final block = _schedule[index];
                                    final start = block.start;
                                    final end = block.end;
                                    final dayLabel =
                                        '${start.year}-${start.month.toString().padLeft(2, '0')}-${start.day.toString().padLeft(2, '0')}';
                                    final timeLabel =
                                        '${start.hour.toString().padLeft(2, '0')}:${start.minute.toString().padLeft(2, '0')}'
                                        ' - '
                                        '${end.hour.toString().padLeft(2, '0')}:${end.minute.toString().padLeft(2, '0')}';

                                    return ListTile(
                                      dense: true,
                                      title: Text(block.task.title),
                                      subtitle: Text('$dayLabel • $timeLabel'),
                                    );
                                  },
                                ),
                        ),
                      ],
                    ),
                  ),
                ],
              ),
            ),
          ],
        ),
      ),
    );
  }
}

/// Core scheduling algorithm
List<ScheduledBlock> generateSmartSchedule({
  required List<Task> tasks,
  required DateTime firstDayStart,
  required DateTime firstDayEnd,
  int maxDaysAhead = 7,
}) {
  // Sort tasks by priority (desc), then duration (asc)
  tasks.sort((a, b) {
    final p = b.priority.compareTo(a.priority);
    if (p != 0) return p;
    return a.estimatedMinutes.compareTo(b.estimatedMinutes);
  });

  final List<ScheduledBlock> result = [];
  final int windowMinutes =
      firstDayEnd.difference(firstDayStart).inMinutes;

  DateTime currentDayStart = firstDayStart;
  DateTime currentDayEnd = firstDayEnd;
  int dayOffset = 0;

  // Remaining tasks (including split parts)
  final List<Task> remaining = List<Task>.from(tasks);

  while (remaining.isNotEmpty && dayOffset <= maxDaysAhead) {
    int usedMinutes = 0;
    final List<Task> scheduledToday = [];

    for (final task in List<Task>.from(remaining)) {
      final int remainingMinutes = windowMinutes - usedMinutes;
      if (remainingMinutes <= 0) break;

      if (task.estimatedMinutes <= remainingMinutes) {
        // Fits fully today
        final start = currentDayStart.add(Duration(minutes: usedMinutes));
        final end = start.add(Duration(minutes: task.estimatedMinutes));
        result.add(ScheduledBlock(task: task, start: start, end: end));
        usedMinutes += task.estimatedMinutes;
        scheduledToday.add(task);
      } else {
        // Doesn't fully fit
        if (task.isLongTerm && remainingMinutes > 0) {
          // Split across days
          final partTask = task.copyWith(
            estimatedMinutes: remainingMinutes,
            title: '${task.title} (part)',
          );
          final start = currentDayStart.add(Duration(minutes: usedMinutes));
          final end = start.add(Duration(minutes: remainingMinutes));
          result.add(ScheduledBlock(task: partTask, start: start, end: end));
          usedMinutes += remainingMinutes;

          // Remaining part goes back to pool for future days
          final leftover = task.copyWith(
            estimatedMinutes: task.estimatedMinutes - remainingMinutes,
          );
          scheduledToday.add(task);
          remaining.add(leftover);
        } else {
          // Can't split or no room: leave for future day
          continue;
        }
      }
    }

    // Remove tasks that were fully scheduled today
    for (final t in scheduledToday) {
      remaining.remove(t);
    }

    // Move to next day if there are still tasks
    if (remaining.isNotEmpty) {
      dayOffset++;
      currentDayStart = DateTime(
        firstDayStart.year,
        firstDayStart.month,
        firstDayStart.day + dayOffset,
        firstDayStart.hour,
        firstDayStart.minute,
      );
      currentDayEnd = currentDayStart.add(Duration(minutes: windowMinutes));
    }
  }

  return result;
}
